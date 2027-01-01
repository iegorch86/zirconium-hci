# Zirconium HCI

Zirconium HCI is a personal x86_64 Fedora bootc desktop image based on
[Zirconium](https://github.com/zirconium-dev/zirconium), using Niri and
DankMaterialShell. It is an immutable, image-based workstation focused on
development, containers, virtualization, and normal desktop use.

Integrated tooling includes:

- [Strata](https://github.com/lgse/strata) as the fully integrated default file manager, replacing Nautilus; folder handling, Open/Save dialogs, and Reveal in File Manager are integrated by default, with the Strata theme dynamically following the active DankMaterialShell/Matugen colors
- Distrobox and container tooling
- libvirt, QEMU, and virt-manager
- Tailscale, NordVPN
- Gaze and Gaze GUI
- Native printing and scanning, including Pantum printer/scanner support

## Red screen after locking or resuming

If Niri stays red and the normal lock screen is gone, press
**Super+Ctrl+Alt+L** to start Swaylock. Wait for the dark background and
circular indicator, then enter your account password and press Enter.
This shortcut also locks an unlocked session. It cannot replace a locker
that still holds the session lock.

If you use Fcitx5 and see flashes after resume, try disabling **Show Input
Method Information when changing focus** in Fcitx5 Global Options, as
reported in [Zirconium #302](https://github.com/zirconium-dev/zirconium/issues/302).
