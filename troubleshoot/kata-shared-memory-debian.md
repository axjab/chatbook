---
title: SSH and docker exec hang in a Kata VM on Debian
description: "Check QEMU shared memory capacity and rule out a stale SSH address after a restart."
type: note
tags: [troubleshoot, kata, qemu, tmpfs, docker, ssh]
status: resolved
hardware: [16 GiB laptop]
symptoms: [SSH hangs before authentication, docker exec times out, VM restarts]
created: 2026-12-17
updated: 2027-01-02
---

# SSH and docker exec hang in a Kata VM on Debian

**Environment** — Debian 13 running two Docker Compose services in separate Kata microVMs with QEMU and virtiofs.

**Related:** [Kata microVM freezes and drops SSH](kata-microvm-freeze-debian13.md) is a later record of the same `/dev/shm` limit, handled by lowering VM memory.

## Symptom

After one VM's memory limit increased, SSH to the other hung at `Connecting`. A shell opened through Docker initially worked, then `docker exec` failed with `ttrpc err: Receive packet timeout`. The VM restarted and its IP changed.

## Cause

**Likely shared memory exhaustion.** Both QEMU command lines showed `mem-path=/dev/shm` and `prealloc=off`. Their combined guest memory was about 10.1 GiB. The host tmpfs had a 7.8 GiB ceiling and only 197 MiB left, even with 5.5 GiB of RAM available. Pages could consume space as the guests touched them.

The owner confirmed recovery after raising the ceiling. No log captured a failed allocation. High I/O pressure showed stalls but did not identify their cause.

## Fix

Check the host and confirm where QEMU backs guest RAM. Keep raw process arguments private.

```bash
free -h
df -h /dev/shm
findmnt /dev/shm
pgrep -af qemu-system | grep -oE 'mem-path=[^, ]+|prealloc=[^, ]+'
cat /proc/pressure/{memory,io}
```

On this host the following live remount preserved the existing mount flags and raised the limit to 12 GiB. Choose a limit for the actual workload and preserve any additional restrictions on your mount.

```bash
sudo mount -o remount,rw,nosuid,nodev,size=12G /dev/shm
df -h /dev/shm
```

Usage stayed at 7.6 GiB and free space rose to 4.5 GiB. A higher ceiling reserves no RAM up front. Heavy use can still cause swapping or memory exhaustion.

## Verify

Retry SSH and the original workload. Check that restarts stop increasing and monitor memory and I/O pressure under load. Replace `demo` with the container name.

```bash
docker inspect -f '{{.RestartCount}} {{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' demo
timeout 10 docker exec demo uptime
```

**Pending persistence check.** The live change expires at reboot. For persistence, inspect the existing mount configuration and update the size in the existing entry if present. A typical Debian fstab entry for this setup is shown below. Avoid duplicate entries.

```fstab
tmpfs /dev/shm tmpfs rw,nosuid,nodev,size=12G,mode=1777 0 0
```

Run `sudo findmnt --verify --verbose` and `sudo systemctl daemon-reload`. Check the size again after reboot.

## If SSH still points to the old address

**Proposed, untested.** Compare the inspected address with the SSH alias. For a fixed address, choose a subnet that avoids Docker, LAN and VPN routes. This illustrative Compose fragment uses a documentation range. Replace both values before deployment.

```yaml
networks:
  lab:
    driver: bridge
    ipam: { config: [{ subnet: 192.0.2.0/24 }] }
services:
  demo:
    networks: { lab: { ipv4_address: 192.0.2.2 } }
```

In this /24, .0 identifies the network and .255 is broadcast. Docker typically uses .1 for the gateway. Check the gateway before choosing .2 or another unused host address.

Merge into the existing service, validate with `docker compose config --quiet` and plan downtime if the bridge needs recreation. Save work before `docker compose down` and `docker compose up -d` in the project directory. This affects the whole project and discards container writable layers. Omit `-v` to retain named volumes. Verify the address after recreation and update the SSH alias.

## Undo

Restore the previous mount configuration and reboot after saving work. For a live reduction, first stop enough workloads to bring tmpfs usage below the old ceiling. To return to dynamic addressing, remove the static address and custom subnet, recreate the network and recheck SSH.

## References

- [Linux tmpfs limits](https://www.kernel.org/doc/html/latest/filesystems/tmpfs.html)
- [QEMU memory backends](https://www.qemu.org/docs/master/system/invocation.html)
- [Compose static addresses](https://docs.docker.com/reference/compose-file/container-spec/#ipv4_address-ipv6_address)
