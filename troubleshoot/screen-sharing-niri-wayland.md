---
title: Full-screen sharing on niri and Wayland
description: "Make browsers share the whole monitor on Debian 13 by pointing niri at the WLR screen-capture portal"
type: note
tags: [troubleshoot, display, wayland, niri, screen-sharing, xdg-desktop-portal, pipewire, debian]
status: resolved
hardware: [Dell Latitude 7390]
symptoms: [browser can share a window but not the entire screen, monitor missing from screen-share picker]
created: 2026-11-07
updated: 2026-12-07
---

# Debian 13 — Fix Full-Screen Sharing on niri/Wayland

**Status:** Resolved  
**Date:** 2026-11-07  
**Tested on:** Dell Latitude 7390 (`catalyst`)  
**Environment:** Debian 13, Wayland, niri, DankMaterialShell

## TL;DR

Full-screen sharing failed because **niri wasn't explicitly configured to use the installed WLR screen-capture portal**.

On a fresh Debian 13 installation running niri:

```bash
sudo apt install --no-install-recommends \
    xdg-desktop-portal \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal-gtk \
    pipewire \
    wireplumber \
    dbus-user-session
```

Create the portal configuration:

```bash
mkdir -p ~/.config/xdg-desktop-portal

cat > ~/.config/xdg-desktop-portal/niri-portals.conf <<'EOF'
[preferred]
default=gtk
org.freedesktop.impl.portal.ScreenCast=wlr
org.freedesktop.impl.portal.Screenshot=wlr
EOF
```

Activate the configuration from within the running niri session:

```bash
dbus-update-activation-environment --systemd \
    WAYLAND_DISPLAY XDG_CURRENT_DESKTOP

systemctl --user restart \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal
```

**Result:** Full-monitor sharing works without installing GNOME or modifying the compositor.

---

## 1. Original Problem

Browsers could share individual windows but could not share the entire desktop/monitor.

Affected browsers:
- Vivaldi
- Chromium
- Firefox

Unsuccessful troubleshooting:
- Switching browsers
- Granting window management permissions
- Installing XDG Desktop Portal packages without configuring backend selection
- Rebooting

Installing `xdg-desktop-portal-gnome` was deliberately avoided because of unwanted dependencies.

## 2. Root Cause

The required packages were installed, but no user-level `niri-portals.conf` existed to explicitly select the WLR backend for screen capture.

Wayland screen sharing uses the following chain:

```text
Browser
   ↓
xdg-desktop-portal
   ↓
xdg-desktop-portal-wlr
   ↓
PipeWire
   ↓
niri / Wayland
```

The configuration fixed portal backend selection. Installing the packages alone had not resolved the issue.

Niri officially recommends `xdg-desktop-portal-gnome` for its full screencasting integration. However, niri also supports the `wlr-screencopy` protocol, and the WLR backend successfully restored full-monitor sharing on this system.

## 3. Fresh Debian Installation

**Prerequisite:** Debian 13 with a functional niri Wayland session. These instructions configure screen sharing, not the entire desktop environment.

### Step 1 — Install dependencies

First, optionally simulate installation to check for package conflicts:

```bash
sudo apt -s install --no-install-recommends \
    xdg-desktop-portal \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal-gtk \
    pipewire \
    wireplumber \
    dbus-user-session
```

If no unwanted removals are proposed, install:

```bash
sudo apt install --no-install-recommends \
    xdg-desktop-portal \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal-gtk \
    pipewire \
    wireplumber \
    dbus-user-session
```

Package responsibilities:

| Package | Purpose |
|---|---|
| `xdg-desktop-portal` | Portal API used by browsers |
| `xdg-desktop-portal-wlr` | Screen capture backend |
| `xdg-desktop-portal-gtk` | General desktop portal functionality |
| `pipewire` | Transfers captured video streams |
| `wireplumber` | PipeWire session management |
| `dbus-user-session` | User-session D-Bus integration |

No GNOME Shell, GNOME portal, or Hyprland portal is required for this tested workaround.

### Step 2 — Configure portal selection

Create the user configuration directory:

```bash
mkdir -p ~/.config/xdg-desktop-portal
```

Create `~/.config/xdg-desktop-portal/niri-portals.conf`:

```ini
[preferred]
default=gtk
org.freedesktop.impl.portal.ScreenCast=wlr
org.freedesktop.impl.portal.Screenshot=wlr
```

This configuration selects:
- `gtk` as the default portal backend
- `wlr` for screen recording and sharing
- `wlr` for screenshots

### Step 3 — Import Wayland environment

Execute inside the running niri session:

```bash
dbus-update-activation-environment --systemd \
    WAYLAND_DISPLAY XDG_CURRENT_DESKTOP
```

This ensures D-Bus and systemd-activated portal processes inherit the correct compositor environment.

### Step 4 — Restart portals

```bash
systemctl --user restart \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal
```

No system reboot is normally required.

### Step 5 — Verify

Check the compositor:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Expected:

```text
niri
```

Check the capture service:

```bash
systemctl --user status \
    xdg-desktop-portal-wlr --no-pager
```

Expected:

```text
Active: active (running)
```

Open a browser-based video call and select the option to share an entire screen/monitor.

**Verified result on catalyst:** Full-monitor sharing works.

## 4. Troubleshooting

If sharing stops working again:

### Check installed packages

```bash
dpkg -l | grep -E \
    'xdg-desktop-portal|pipewire|wireplumber'
```

### Check the portal configuration

```bash
cat ~/.config/xdg-desktop-portal/niri-portals.conf
```

Verify that `ScreenCast=wlr` is present.

### Check the Wayland environment

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$WAYLAND_DISPLAY"

systemctl --user show-environment |
    grep -E 'XDG_CURRENT_DESKTOP|WAYLAND_DISPLAY'
```

If the compositor environment is missing from systemd, repeat step 3.

### Check service status

```bash
systemctl --user status \
    xdg-desktop-portal \
    xdg-desktop-portal-wlr \
    pipewire \
    wireplumber \
    --no-pager
```

### Inspect logs

```bash
journalctl --user -b \
    -u xdg-desktop-portal \
    -u xdg-desktop-portal-wlr \
    --no-pager -n 80
```

### Restart the services

```bash
dbus-update-activation-environment --systemd \
    WAYLAND_DISPLAY XDG_CURRENT_DESKTOP

systemctl --user restart \
    xdg-desktop-portal-wlr \
    xdg-desktop-portal
```

Retry sharing. If it still fails, inspect the logs rather than installing additional portal backends blindly.

## 5. Important Notes

- **niri and Hyprland use different portal configurations.** These instructions are specifically for niri.
- `xdg-desktop-portal-hyprland.service` being absent is normal on this configuration.
- `xdg-desktop-portal-wlr` was tested successfully with niri for full-monitor sharing, even though niri officially recommends the GNOME portal.
- WLR may not provide all of niri's official per-window screencasting capabilities.
- Do not install GNOME Shell or replace DankMaterialShell to solve this issue.
- The configuration persists across reboots.
- If another portal configuration is introduced later, verify that it does not override the intended backend selection.
- The Dell Latitude 7390's reported Ubuntu freezing issues are separate from this screen-sharing issue. A general upstream resolution was not confirmed.
- No browser modifications, proprietary display drivers, or Ubuntu installation were required.

## 6. References

- [niri — Screencasting](https://niri-wm.github.io/niri/Screencasting.html)
- [niri — Important Software](https://niri-wm.github.io/niri/Important-Software.html)
- [xdg-desktop-portal-wlr — GitHub](https://github.com/emersion/xdg-desktop-portal-wlr)
- [Debian 13 — xdg-desktop-portal-wlr package](https://packages.debian.org/trixie/xdg-desktop-portal-wlr)
- [XDG Desktop Portal Documentation](https://flatpak.github.io/xdg-desktop-portal/)
