---
title: DisplayLink dock on Debian 13 with niri
description: "Install the DisplayLink driver and fix EVDI kernel-module errors for a USB-C dock"
type: note
tags: [troubleshoot, hardware, display, dock, displaylink, evdi, dkms, debian, niri]
status: reported
hardware: [Dell Latitude 7390, HP USB-C Universal Dock]
symptoms: [dock displays need the proprietary DisplayLink driver, missing kernel headers, duplicate evdi DKMS registration]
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

**Verify:**

```bash
dkms status
sudo modprobe evdi
niri msg outputs
```

DisplayLink requires the proprietary userspace driver and the EVDI kernel module to operate.
