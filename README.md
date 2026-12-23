# zflip3-fedora-b2q

Public build for Fedora 45 KDE (aarch64) on Samsung Galaxy Z Flip3 5G (`b2q`) with the
qiiin 7.3.10 b2q kernel series (same patches/config as the 7.3.10 OpenWrt kernel build).

Workflow `fedora-7.3.10-b2q`:

- `kernel`: Linux 7.3.10 + `patches/linux/*.patch` + `configs/nura-sm8350.config` +
  `configs/b2q.fragment`; cover display is made the primary output; builds `Image.gz`,
  `sm8350-samsung-b2q.dtb`, `modules.tar.zst`, `kernel.config`, `kernelrelease`.
- `rootfs`: Fedora 45 KDE official aarch64 RAW -> rootfs tar.zst, with 7.3.10 modules,
  firmware from the public arch rootfs, fstab, SDDM autologin, sshd/NetworkManager/bluetooth.

Trigger: Actions -> `fedora-7.3.10-b2q` -> Run workflow. Artifacts:
`kernel-7.3.10-full` and `fedora45-kde-rootfs-7.3.10`.

Kernel source: kernel.org 7.3.10. Patches/configs: qiiin zflip3 7.3.10 series.
Firmware is downloaded from the public noas-slopware release; no proprietary blob is stored here.
