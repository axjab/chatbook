---
title: DisplayLink dock on Debian 13 with niri
description: "Install the DisplayLink driver, fix EVDI kernel-module errors, and restore dock monitors after a kernel update"
type: note
tags: [troubleshoot, hardware, display, dock, displaylink, evdi, dkms, debian, niri, kernel-update, monitor]
status: resolved
hardware: [Dell Latitude 7390, HP USB-C Universal Dock]
symptoms: [dock displays need the proprietary DisplayLink driver, missing kernel headers, duplicate evdi DKMS registration, can't connect to external monitors after an update]
created: 2026-11-04
updated: 2026-12-07
---

# DisplayLink — Debian 13 / Niri

**Hardware:** Dell Latitude 7390, HP USB-C Universal Dock.

## Installation

DisplayLink uses proprietary drivers requiring an additional APT repository and signing key.

1. Visit [Synaptics DisplayLink Downloads](https://www.synaptics.com/products/displaylink-graphics/downloads/ubuntu).
2. Follow the official instructions to install the APT keyring and repository.
3. Install the driver:

```bash
sudo apt update
sudo apt install displaylink-driver
```

## Troubleshooting

**Missing kernel headers:**

```bash
sudo apt install "linux-headers-$(uname -r)"
```

**Duplicate EVDI DKMS registration:**

```bash
dkms status
sudo dkms remove evdi/1.15.1 --all
sudo dpkg --configure -a
```

Only remove the DKMS registration if the duplicate-module error occurs.

## External monitors gone after a kernel update

**Status:** resolved — the owner confirmed on 2026-12-07 that the monitors came back.

**Symptom:** after a system update, the dock's external monitors stopped working.

**Cause:** the update installed a new kernel (6.12.113 → 6.12.118), but the EVDI module was built only for the old one. The headers for the new kernel were not installed, so DKMS (the system that rebuilds out-of-tree kernel modules) could not rebuild EVDI. `dkms status` listed evdi only for the old kernel, while `uname -r` showed the new one.

**Fix:**

```bash
# confirm the mismatch: evdi listed only for an older kernel than uname -r
uname -r
dkms status

# install headers for the running kernel
sudo apt install "linux-headers-$(uname -r)"

# build evdi for the running kernel; the monitors came back right after this
sudo dkms autoinstall

# finish the headers package if its install script failed (see note below)
sudo dpkg --configure -a
```

Note: when the headers were installed, the automatic DKMS build that runs with them failed ("Build of evdi.ko failed"), leaving the headers package half-configured. Running `sudo dkms autoinstall` by hand straight afterwards succeeded. The reason for the first failure is unknown; if it happens again, read `/var/lib/dkms/evdi/1.15.1/build/make.log`.

**Verify:** `dkms status` lists evdi as `installed` for the kernel that `uname -r` shows, and `niri msg outputs` lists the dock's monitors.

**Prevent it:** install the headers metapackage so every future kernel update brings matching headers and DKMS rebuilds EVDI on its own. Installed on 2026-12-07 (reported); it will be proven by the next kernel update.

```bash
sudo apt install linux-headers-amd64
```

**Fallback:** if EVDI will not build for a new kernel, boot the previous kernel from GRUB's "Advanced options" until a newer DisplayLink driver is released.

## Verify the installation

**Verify:**

```bash
dkms status
sudo modprobe evdi
niri msg outputs
```

DisplayLink requires the proprietary userspace driver and the EVDI kernel module to operate.
