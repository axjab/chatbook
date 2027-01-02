---
title: Kata microVM freezes and drops SSH on Debian 13
description: "SSH to a Kata microVM keeps dropping because the VMs are allowed more memory than the host's /dev/shm holds; size them to fit"
type: note
tags: [troubleshoot, kata-containers, docker, microvm, memory, shm, ssh, virtio-fs, debian]
status: reported
hardware: [x86-64 laptop with 16 GB RAM]
symptoms: [SSH connection to the microVM keeps getting interrupted, VM stops responding and must be restarted, container turns unhealthy during builds or large file searches]
created: 2027-01-02
updated: 2027-01-02
---

# Kata microVM freezes and drops SSH on Debian 13

**Environment:** Debian 13 host with 16 GB RAM, Docker, Kata Containers 4.4.0 (Rust runtime, QEMU, virtio-fs). Two microVMs defined in Docker Compose. Setup: [Running an agent in a Kata Containers microVM](../ai-mastery/kata-agent-sandbox.md).

**Status (2027-01-02):** lower memory limit applied. Not yet proven under heavy work.

**Related:** [SSH and docker exec hang in a Kata VM](kata-shared-memory-debian.md) records the same `/dev/shm` limit, handled by raising the cap instead of lowering VM memory.

## Symptom

SSH to the microVM dropped and the VM had to be restarted. It happened three times in three days, each time during heavy work: Go tests twice, a recursive search of the home folder once.

SSH was not at fault. The whole VM stopped: logs inside it ended abruptly, with no shutdown or disconnect message. Laptop sleep was ruled out, because SSH sessions reconnected within seconds after long pauses.

## Cause

**Most likely: the VMs ran out of `/dev/shm` on the host.**

With QEMU and virtio-fs, Kata stores each VM's memory in a file in the host's `/dev/shm`. That area is capped at half the host's RAM by default. The file grows as the VM touches memory. Kata's documentation says a running VM that [goes past the cap fails](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-use-virtio-fs-with-kata.md).

| | Size |
|---|---|
| First VM, `mem_limit: 10g` | 10,272 MiB |
| Second VM, `mem_limit: 4g` | 4,128 MiB |
| Total the VMs could claim | about 14.1 GiB |
| Host `/dev/shm` | 7.8 GiB |

- **Verified:** the overcommit above, and that Kata adds 32 MiB to each limit in this setup. In the one crash checked on the host, the VM stopped answering, its health check timed out, and Kata shut it down. The host log excerpt had no out-of-memory line.
- **Not verified:** that `/dev/shm` was full at that moment. No log recorded it directly.
- **Contributing:** `reclaim_guest_freed_memory` is off by default, so memory a VM has used stays taken on the host until the VM stops.

## Fix

**Rule:** the memory limits of all Kata VMs running at the same time must total less than the host's `/dev/shm`, with some room to spare.

1. Lower the limit in the Compose file. **Verified** from inside the VM: it now has a 7 GiB limit.

   ```yaml
   services:
     vm-one:
       # Stored in the host's /dev/shm. Kata adds 32 MiB.
       mem_limit: 7g
   ```

2. Run only one VM at a time until the host has more RAM (**Decided**). A profile stops a plain `docker compose up -d` from starting the second VM (**Proposed**):

   ```yaml
     vm-two:
       profiles: [vm-two]
       restart: "no"
   ```

3. Recreate the VM. This ends every session inside it.

   ```sh
   docker compose up -d --force-recreate vm-one
   ```

### If the VM needs more memory

**Proposed**, not confirmed as applied:

- **Return freed memory to the host.** Copy Kata's packaged configuration file to `/etc/kata-containers/`, set `reclaim_guest_freed_memory = true` in the copy, and point `ConfigPath` in `/etc/docker/daemon.json` at it. Restart Docker, then recreate the VM. On 2027-01-02 the VM did not have this active.
- **Raise the cap.** This adds no memory; it only lets VMs take more of the host's. Leave enough for the host itself.

  ```sh
  # lasts until reboot; set size= on the /dev/shm line in /etc/fstab to keep it
  sudo mount -o remount,size=10G /dev/shm
  ```

## Verify

On the host:

```sh
# memory given to each running VM; the total must be below the /dev/shm size
pgrep -af qemu-system | grep -oE -- '-m [0-9]+M|free-page-reporting=on'
df -h /dev/shm
```

`free-page-reporting=on` appears only when reclaim is active.

The fix is proven once the VM survives the kind of work that used to freeze it. If it freezes again, run `df -h /dev/shm` **before** restarting it. If there is plenty of space left, this is not the cause; check `virtiofsd` next.

## Undo

Restore the previous `mem_limit` and recreate the VM. For the optional steps, point `ConfigPath` back at the packaged file and restart Docker, or remount `/dev/shm` at its old size and remove the `/etc/fstab` change.
