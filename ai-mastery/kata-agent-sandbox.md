---
title: Running an agent in a Kata Containers microVM
description: "Install Kata Containers for Docker, prove it isolates in a VM, and run Claude Code inside it"
type: note
tags: [ai, agents, isolation, kata-containers, docker, claude-code]
created: 2026-12-10
updated: 2026-12-10
---

# Running an agent in a Kata Containers microVM

**Status (2026-12-10):** Kata 4.4.0 is installed and registered with Docker. A Kata container boots its own VM, reaches the network and a shared folder, and passes both side-by-side isolation tests (**Verified** from the owner's command output). The agent image and an agent run are **Pending**.

## Why Kata

A normal Docker container (`runc`) is a group of host processes with a restricted view. It shares the host's kernel, so a container escape lands on the host. [Kata Containers](https://github.com/kata-containers/kata-containers) runs each container inside a lightweight virtual machine (a *microVM*) with its own kernel. An escape then lands in the VM, not on the host. You opt in per container with `docker run --runtime kata`; nothing else changes.

That makes it a candidate for the open task "select an isolated agent runtime" in [ai-mastery.todo.md](ai-mastery.todo.md). With Kata, letting an agent run without approval prompts becomes a reasonable choice.

## What the upstream docs leave out

The [quick-start guide](https://github.com/kata-containers/kata-containers/blob/main/docs/quick-start-guide.md) covers only Kubernetes. The Docker steps are in [installation.md](https://github.com/kata-containers/kata-containers/blob/main/docs/installation.md), not the quick start:

- the `vhost` kernel modules
- the Docker registration
- the Docker version needed

Nothing upstream goes past a single `uname -r` test or covers running an agent. This page is the full path.

## 1. Check the host

| Check | Command | Good result |
|---|---|---|
| CPU virtualization | `grep -E -o '(vmx\|svm)' /proc/cpuinfo \| sort -u` | `vmx` (Intel) or `svm` (AMD) |
| KVM device | `ls -l /dev/kvm` | the device exists |
| Bare metal or VM | `systemd-detect-virt` | `none`; anything else means nested virtualization must be enabled |
| Docker version | `docker version --format '{{.Server.Version}}'` | 26 or newer |
| Tools | `command -v curl jq zstd` | all three found |

If `/dev/kvm` is missing, load the module: `sudo modprobe kvm_intel` or `sudo modprobe kvm_amd`.

## 2. Load the vhost modules

Kata talks to its agent inside the VM over VSOCK (`vhost_vsock`), and networking needs `vhost_net`. Load them now and on every boot:

```sh
sudo modprobe vhost_vsock
sudo modprobe vhost_net
printf 'vhost_vsock\nvhost_net\n' | sudo tee /etc/modules-load.d/kata-containers.conf
lsmod | grep -E 'vhost_(vsock|net)'
```

**Persists:** the file in `/etc/modules-load.d/`. **Undo:** delete that file.

## 3. Install Kata from the release tarball

```sh
export VERSION=$(curl -sSL https://api.github.com/repos/kata-containers/kata-containers/releases/latest | jq -r .tag_name)
ARCH=amd64   # arm64 on aarch64 hosts
curl -fL -o kata-static.tar.zst \
  "https://github.com/kata-containers/kata-containers/releases/download/${VERSION}/kata-static-${VERSION}-${ARCH}.tar.zst"
sudo tar -xvf kata-static.tar.zst -C /
cat /opt/kata/VERSION
```

- **Download size:** about 1 GB for 4.4.0.
- **Where it goes:** everything lands under `/opt/kata/`. **Undo:** `sudo rm -rf /opt/kata`.
- **Which runtime:** from 4.0 the default runtime is the Rust one (`runtime-rs`), at `/opt/kata/runtime-rs/bin/containerd-shim-kata-v2`. The older Go runtime is deprecated.
- **Version check:** if `VERSION` is empty, the GitHub API call failed (often rate limiting). Check `echo $VERSION` before downloading.

## 4. Register Kata with Docker

`/etc/docker/daemon.json` (merge into the file if it already exists):

```json
{
  "runtimes": {
    "kata": {
      "runtimeType": "/opt/kata/runtime-rs/bin/containerd-shim-kata-v2",
      "options": {
        "ConfigPath": "/opt/kata/share/defaults/kata-containers/runtime-rs/configuration-qemu-runtime-rs.toml"
      }
    }
  }
}
```

```sh
sudo jq . /etc/docker/daemon.json          # catches JSON typos before the restart
sudo systemctl restart docker
docker info --format '{{json .Runtimes}}' | jq 'keys'   # must include "kata"
```

`ConfigPath` selects QEMU as the VM engine, which upstream tests with Docker. Don't edit the packaged config: an upgrade overwrites it. To customise, copy it to `/etc/kata-containers/` and point `ConfigPath` at the copy.

## 5. Smoke test

```sh
docker run --runtime kata --rm ubuntu:24.04 uname -r
```

This prints the guest kernel (6.18.62 in Kata 4.4.0), not the host's. If it fails, the cause is in the logs:

```sh
sudo journalctl -u docker -u containerd --since '5 min ago' | grep -iE 'kata|error' | tail -30
```

A healthy run logs "qemu process started", "Client connected" (virtiofsd), "connect agent", then "resource clean up" and "delete hypervisor" on exit. That ending is the normal teardown from `--rm`, not a failure.

## 6. Network and shared-folder test

```sh
mkdir -p ~/kata-test
docker run --runtime kata --rm -u "$(id -u):$(id -g)" -v ~/kata-test:/work ubuntu:24.04 \
  sh -c 'getent hosts api.anthropic.com && touch /work/hello && ls -ln /work'
ls -l ~/kata-test/hello
rm -r ~/kata-test
```

You should see an address for the name, and the file should be owned by your user on the host. Host folders reach the VM through virtio-fs, and user ids pass through unchanged.

## 7. Prove it is a VM: side-by-side tests

Both tests run the same thing under `runc` and `kata`.

**Test A: what each environment reports about itself.**

```sh
probe='
echo "  kernel:     $(uname -r)"
echo "  uptime (s): $(cut -d" " -f1 /proc/uptime)"
echo "  cpus:       $(nproc)"
echo "  memory kB:  $(grep MemTotal /proc/meminfo | tr -s " " | cut -d" " -f2)"
echo "  hw vendor:  $(cat /sys/class/dmi/id/sys_vendor)"
echo "  hw model:   $(cat /sys/class/dmi/id/product_name)"
'
echo "== host";  sh -c "$probe"
echo "== runc";  docker run --rm --runtime runc ubuntu:24.04 sh -c "$probe"
echo "== kata";  docker run --rm --runtime kata ubuntu:24.04 sh -c "$probe"
```

| | host | runc | kata |
|---|---|---|---|
| kernel | host kernel | same as host | its own kernel |
| uptime | since host boot | same as host | a few seconds |
| cpus / memory | all of the host's | same as host | 1 CPU, about 2 GiB |
| hw vendor / model | real hardware | same as host | missing: the Kata guest exposes no DMI hardware information |

**Test B: what the host can see.**

```sh
docker run -d --rm --name t-runc --runtime runc ubuntu:24.04 sleep 4242
docker run -d --rm --name t-kata --runtime kata ubuntu:24.04 sleep 4343
sleep 3
echo "== container processes visible on the host:"; pgrep -af 'sleep 4[23]4[23]'
echo "== VMs running on the host:";                  pgrep -af qemu-system | cut -c1-150
docker rm -f t-runc t-kata
```

`sleep 4242` (runc) appears as an ordinary host process. `sleep 4343` (kata) does not appear, because it runs inside the guest kernel. The host sees only a `qemu-system-x86_64` process named `sandbox-<container id>`, which ties the VM to the Kata container.

**How to judge:** the uptime row and the missing `sleep 4343` are the decisive signs, because a normal container can't fake either.

## 8. Build the agent image

This is a trimmed version of Anthropic's [Claude Code devcontainer](https://github.com/anthropics/claude-code/tree/main/.devcontainer). It builds from standard input, so no files are needed:

```sh
docker build -t kata-agent - <<'EOF'
FROM node:24-slim
RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates curl ripgrep procps less \
 && rm -rf /var/lib/apt/lists/*
RUN npm install -g @anthropic-ai/claude-code
RUN mkdir -p /workspace /home/node/.claude && chown -R node:node /workspace /home/node/.claude
USER node
ENV CLAUDE_CONFIG_DIR=/home/node/.claude DISABLE_AUTOUPDATER=1
WORKDIR /workspace
CMD ["claude"]
EOF
```

- **The `chown` line is required.** A new named volume copies the folder's owner from the image. Without it, the login volume is owned by root and Claude Code can't save the login.
- **Auto-update is off** because a non-root user can't update a global npm install. To update, rebuild the image.
- **User id:** `node` is uid 1000. If your host user isn't uid 1000, files the agent writes will have a different owner.
- **Building doesn't use Kata.** `docker build` runs with the normal runtime. Kata applies only to `docker run --runtime kata`.

## 9. Run the agent

```sh
cd ~/path/to/project     # the agent sees only this folder
docker run --runtime kata -it --rm --name agent \
  --cpus 2 --memory 4g \
  -v claude-home:/home/node/.claude \
  -v "$PWD":/workspace \
  kata-agent
```

- **First run:** Claude Code prints a login URL. Open it in a browser on the host and paste the code back. The login is kept in the `claude-home` volume.
- **API key instead:** add `-e ANTHROPIC_API_KEY`. It copies the key from your shell environment, so the key never appears on the command line.
- **Check it is in the VM**, from a second terminal: `docker exec agent uname -r` should show the guest kernel.

**Without approval prompts:** append `claude --dangerously-skip-permissions` after the image name. Claude Code refuses this flag as root; the image runs as `node`, so it works. The agent can still reach:

- the mounted project, read-write
- the open internet
- the saved login

Never mount `$HOME`, `~/.ssh` or `/var/run/docker.sock`. The Docker socket would let the agent start ordinary containers on the host, outside the VM.

## Kata defaults and limits that matter here

- **VM size is fixed at start.** It's a base of 1 vCPU and 2 GiB plus whatever `--cpus` and `--memory` you pass, up to 8 vCPUs and about 15.5 GiB per VM. `docker update` doesn't resize a running Kata container; restart it instead.
- **Not supported:** `--net=host`, `--privileged` (by default) and `--link` ([Limitations](https://github.com/kata-containers/kata-containers/blob/main/docs/Limitations.md)).
- **File watchers:** they don't fire inside the VM when you edit shared files on the host (virtio-fs). This matters for hot-reload dev servers, not for the agent.
- **Each container is a separate VM:** startup takes a few seconds longer than `runc`.

## If you migrate to Podman

Kata doesn't support Podman ([Limitations](https://github.com/kata-containers/kata-containers/blob/main/docs/Limitations.md), [issue #722](https://github.com/kata-containers/kata-containers/issues/722)). The options, in order of preference:

| Option | Isolation | Notes |
|---|---|---|
| **libkrun** (`crun` with krun support, runtime name `krun`) | microVM with its own kernel, the same level as Kata | Needs KVM. Best supported on Fedora (`crun-krun`); check Debian packaging first with `apt-cache policy libkrun crun`. |
| **gVisor** (`runsc`) | a kernel in user space, a step below a VM | Well supported with Podman and doesn't need KVM. Some programs run slower or don't work. |
| **nerdctl + Kata** | unchanged | Not Podman: Docker-style commands on containerd, which Kata recommends. It keeps this whole setup. |

To migrate to libkrun, select it with `podman run --runtime krun ...`. Then rerun the side-by-side tests in section 7 under Podman. A different kernel and an uptime of seconds mean it works.

**Status:** **Proposed**, not tested.

## What was verified (2026-12-10)

From the owner's command output on a Debian 13 host:

- Kata **4.4.0** is installed. Docker **29.10.1** lists the `kata` runtime.
- The journal shows the full VM lifecycle with no errors:
  - **Configuration:** the QEMU runtime-rs config file.
  - **Guest:** kernel 6.18.62 on an Ubuntu-based guest image.
  - **VM defaults:** 1 vCPU and 2048 MiB, sized at start.
- Inside a Kata container:
  - **Name resolution works.**
  - **Shared folders work:** a file written to a bind-mounted folder appears on the host owned by the user (uid 1000).
- Test A, on a bare-metal laptop with 8 CPUs and 16 GiB:
  - **host and runc:** identical results. They report the same Debian 6.12 kernel and the same uptime of about 3.4 days, and see all 8 CPUs, all 16 GiB and the real laptop hardware.
  - **kata:** kernel 6.18.62, uptime 2.7 seconds, 1 CPU, about 2 GiB, and no hardware information.
- Test B:
  - **runc:** the host lists `sleep 4242` as its own process.
  - **kata:** the host doesn't list `sleep 4343`. It lists one QEMU process whose name, `sandbox-<id>`, matches the Kata container's ID.

## Where to resume

1. Build the image (section 8) and run the agent (section 9). The first network connection is the Claude Code login. If it hangs, check IPv6 routing inside the VM first, because name lookup returned an IPv6 address.
2. If the agent run works, mark "select an isolated agent runtime" done in [ai-mastery.todo.md](ai-mastery.todo.md), and decide whether to restrict outbound network access.
