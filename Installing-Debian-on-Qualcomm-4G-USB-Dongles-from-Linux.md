# Installing Debian on Qualcomm 4G USB Dongles from Linux

> [!WARNING]
> **This procedure can permanently brick the device.**
>
> You are writing directly to the device's eMMC, including the partition table and bootloader. A mistake in the firmware, partition name, or image can leave the device unable to boot.
>
> Make a complete backup of the original eMMC **before writing anything**.

> [!IMPORTANT]
> This guide documents a workflow used with **Qualcomm MSM8916 / UZ801-style 4G USB dongles** and related devices.
>
> Devices that look identical externally are not necessarily identical internally. Firmware, partition layouts, bootloaders, EDL entry methods, and GPIO mappings may differ between revisions and vendors.
>
> Do **not** assume this guide applies to a device solely because its web interface is named `4G MIFI`.

## Overview

The installation process is:

```text
Stock firmware
     │
     ├── Obtain ADB
     │
     ├── Reboot into Qualcomm EDL
     │
     ├── Backup entire eMMC
     │
     ├── Backup device-specific partitions
     │
     ├── Replace aboot
     │
     ├── Erase boot + reset
     │
     ▼
Fastboot
     │
     ├── Flash new GPT
     ├── Flash bootloader components
     ├── Flash Linux boot/rootfs
     ├── Restore device-specific partitions
     │
     ▼
Debian
```

The important distinction is that **EDL is used for the initial bootloader modification**, while **fastboot is used for most of the firmware installation**.

---

# 1. Requirements

You will need:

* A compatible Qualcomm 4G USB dongle
* A Linux computer
* USB connection between the computer and dongle
* Docker
* `adb`
* `fastboot`
* The firmware intended for your **exact device/revision**
* Enough disk space for a complete eMMC dump

The EDL container used below packages bkerler's `edl` tool and exposes its normal EDL commands. The published `yonle/edl` image documents the same `/dev/bus/usb` + `/mnt` workflow used here.

### Debian / Ubuntu

```bash
sudo apt install adb fastboot docker.io
```

### Fedora

```bash
sudo dnf install android-tools docker
```

Start Docker if necessary:

```bash
sudo systemctl enable --now docker
```

---

# 2. Obtain the Debian image (OpenStick-Builder)

The firmware used in the flashing steps below is produced by **[LongQT-sea/OpenStick-Builder](https://github.com/LongQT-sea/OpenStick-Builder)**. It uses the precompiled postmarketOS kernel for MSM8916 devices and generates a ready-to-flash Debian image.

The easiest way to get the firmware is to download the pre-built release from the GitHub releases page:

**https://github.com/LongQT-sea/OpenStick-Builder/releases/tag/v1.2**

Download the release artifact (a `.zip` file) and extract it. The extracted `files/` directory contains everything needed for flashing:

```text
gpt_both0.bin
aboot.mbn
hyp.mbn
rpm.mbn
sbl1.mbn
tz.mbn
boot.bin
rootfs.bin
```

> [!NOTE]
> If you need to customize the image (add/remove packages), you can build it yourself by forking the repository and running the **Build** workflow on GitHub Actions. Edit `scripts/setup.sh` to change the package set, then download the resulting artifact. For a fully local build on Ubuntu 22.04, see the repository's build instructions. Most users do not need this — the release artifact works out of the box.

---

# 3. Prepare the EDL container

Create a directory that will be shared between Linux and the container.

```bash
mkdir -p "$HOME/shared"
```

Download the EDL container:

```bash
docker pull yonle/edl:latest
```

Create the container:

```bash
docker create \
  --name edl \
  --privileged \
  -v /dev/bus/usb:/dev/bus/usb \
  -v "$HOME/shared:/mnt" \
  yonle/edl:latest \
  sleep Infinity
```

The host directory:

```text
$HOME/shared/
```

appears inside the container as:

```text
/mnt/
```

Therefore, files placed in `$HOME/shared` from Linux can be accessed as `/mnt/<filename>` inside the container.

---

# 4. Install EDL USB permissions

Copy the driver's files out of the container:

```bash
docker cp edl:/root/misc/Drivers .
docker cp edl:/root/misc/install-linux-edl-drivers.sh .
```

Run the installer:

```bash
sudo ./install-linux-edl-drivers.sh
```

The installer may suggest rebooting or rebuilding the initramfs.

A reboot is not necessarily required immediately. Reloading the relevant USB serial drivers may be sufficient:

```bash
sudo modprobe -r qcserial
sudo modprobe -r cdc-acm
```

If either module is not currently loaded, `modprobe -r` may simply report an error; that does not necessarily indicate a problem.

> [!NOTE]
> Some Linux systems, especially Fedora/RHEL-derived systems, may have `ModemManager` attempting to claim the device. If EDL cannot communicate with the dongle, temporarily stop `ModemManager` and try again.
>
> ```bash
> sudo systemctl stop ModemManager
> ```
>
> The upstream EDL project specifically recommends preventing `ModemManager` from interfering with EDL devices.

---

# 5. Enter Qualcomm EDL mode

There are several ways to enter EDL. **Use the method appropriate for your exact device.** The postmarketOS wiki maintains a device-specific guide for the Zhihe series:

**https://wiki.postmarketos.org/wiki/Zhihe_series_LTE_dongles_(generic-zhihe)#How_to_enter_flash_mode**

## Method A: ADB from the stock firmware

Some devices expose an undocumented USB debugging page in their stock web interface.

For the devices on which this method is known to work:

```text
http://192.168.100.1/usbdebug.html
```

The page may appear completely blank.

The dongle should restart, after which ADB becomes available.

Check:

```bash
adb devices
```

Then:

```bash
adb reboot edl
```

The device should disconnect from its normal USB interface and reappear as a Qualcomm EDL device.

> [!IMPORTANT]
> The `/usbdebug.html` method is firmware-specific. A blank page or a different web interface does not mean the device supports this procedure.

## Method B: Hardware EDL entry

Some UZ801 devices can be placed into EDL by briefly shorting the USB **D+** line to ground shortly after boot.

The OpenStick documentation describes approximately **3–5 seconds after boot** for the UZ801 procedure.

> [!CAUTION]
> Do not blindly short USB pins on an unknown device.
>
> USB connector layouts and board revisions can differ. Confirm the correct EDL procedure and test points for your exact board before applying a short.

When successful, the device should appear to Linux as a Qualcomm EDL/9008 device.

Check:

```bash
lsusb
```

---

# 6. Copy the firmware files into the shared directory

Copy the firmware files produced by OpenStick-Builder (extracted from the release zip) into `$HOME/shared/` on the host. The expected files are:

```text
gpt_both0.bin
aboot.mbn
hyp.mbn
rpm.mbn
sbl1.mbn
tz.mbn
boot.bin
rootfs.bin
```

Inside the container, these are visible at `/mnt/`.

---

# 7. Run all EDL commands

Once the dongle is in EDL mode, start the container and run the complete EDL sequence in one go.

> [!IMPORTANT]
> The first block reads from the device. **Do not skip it.** The backups it produces are the only way to recover the device if something later goes wrong.
>
> If the backup files already exist in `$HOME/shared/`, the `edl rf` and `edl r` commands below will overwrite them. Move or rename them first if you want to keep them.

```bash
docker start edl

docker exec -it edl su -l -c '
cd /mnt

# Inspect the existing partition table
edl printgpt

# Full eMMC backup
edl rf /mnt/orig_fw.bin

# Per-partition backups of device-specific data
for n in fsc fsg modem modemst1 modemst2 persist sec; do
    edl r "$n" "$n.bin"
done

# Write the replacement bootloader
edl w aboot /mnt/aboot.mbn

# Erase boot and reset to transition into fastboot
edl e boot
edl reset
'
```

The purpose of erasing `boot` is not to install Linux yet. On this device family, the modified bootloader uses the missing/erased `boot` partition to enter fastboot instead of attempting to boot the normal OS.

After the reset, the USB device should change from EDL to fastboot.

Check from the host:

```bash
fastboot devices
```

You should see a device listed.

> [!WARNING]
> **Do not use an arbitrary `aboot.mbn`.**
>
> The bootloader must be intended for the target SoC/device family. The `aboot.mbn` from OpenStick-Builder is built for MSM8916 and is the correct one to use.

> [!CAUTION]
> Do not restore another person's `modemst`, `persist`, `fsg`, or similar calibration partitions onto your device. They may contain device-specific radio/calibration information.

---

# 8. Flash the new GPT

From the host machine (not inside the container), where `fastboot` is available:

```bash
fastboot flash partition gpt_both0.bin
```

> [!WARNING]
> Flashing a new GPT changes the device's partition layout.
>
> `gpt_both0.bin` must correspond to the firmware and device being flashed. Do not substitute a GPT from another device.

---

# 9. Flash the bootloader components

```bash
fastboot flash aboot aboot.mbn
fastboot flash hyp hyp.mbn
fastboot flash rpm rpm.mbn
fastboot flash sbl1 sbl1.mbn
fastboot flash tz tz.mbn
```

---

# 10. Flash the Linux kernel and root filesystem

```bash
fastboot flash boot boot.bin
fastboot flash rootfs rootfs.bin
```

---

# 11. Restore the original device-specific partitions

```bash
for n in fsc fsg modem modemst1 modemst2 persist sec; do
    fastboot flash "$n" "$n.bin"
done
```

---

# 12. Reboot

```bash
fastboot reboot
```

The device should boot the installed Debian image. The first boot may take longer than a normal boot.

---

# 13. Debian network configuration

The following values are for the Debian image produced by OpenStick-Builder and are **not universal defaults for every compatible dongle**.

| Setting             | Value           |
| ------------------- | --------------- |
| Wi-Fi SSID          | `4G-UFI-XX`     |
| Wi-Fi password      | `1234567890`    |
| Web/network address | `192.168.100.1` |
| Username            | `user`          |
| Password            | `1`             |

The `XX` portion of the SSID may depend on the particular image/device configuration.

---

# 14. Post-install: fix the device tree for non-UZ801 boards

The OpenStick-Builder image defaults to the **UZ801 v3** device tree (`yiming-uz801v3`). If your device is not a UZ801, you must change the device tree in `/boot/extlinux/extlinux.conf` to match your board.

Edit the file:

```bash
sudo nano /boot/extlinux/extlinux.conf
```

Replace `yiming-uz801v3` with the correct device tree for your board:

| Board | Device tree |
|---|---|
| **UZ801** | `yiming-uz801v3` (default, no change needed) |
| **UF896** | `thwc-uf896` |
| **UFIxxx** | `thwc-ufi001c` |
| **JZxxx** | `jz01-45-v33` |
| **MF800** | `fy-mf800` |

One-line replacements:

```bash
# UF896
sudo sed -i 's/yiming-uz801v3/thwc-uf896/' /boot/extlinux/extlinux.conf

# UFIxxx
sudo sed -i 's/yiming-uz801v3/thwc-ufi001c/' /boot/extlinux/extlinux.conf

# JZxxx
sudo sed -i 's/yiming-uz801v3/jz01-45-v33/' /boot/extlinux/extlinux.conf

# MF800
sudo sed -i 's/yiming-uz801v3/fy-mf800/' /boot/extlinux/extlinux.conf
```

Reboot after making the change. If the device tree is wrong, the device may fail to boot or have non-functional peripherals.

> [!IMPORTANT]
> The device tree names are taken from the OpenStick-Builder repository. If your board is not listed, check the `dtbs` directory in the repository for the available device trees.

---

# 15. Post-install: update the kernel (optional)

The Debian image from OpenStick-Builder ships with a specific kernel version. To update it to the latest postmarketOS kernel:

1. Browse the postmarketOS mirror for the latest kernel package:
   **[http://mirror.postmarketos.org/postmarketos/master/aarch64/](http://mirror.postmarketos.org/postmarketos/master/aarch64/)**

2. Look for a file named `linux-postmarketos-qcom-msm8916-<version>.apk`.

3. Download and extract it over the running system:

   ```bash
   wget -O - http://mirror.postmarketos.org/postmarketos/master/aarch64/linux-postmarketos-qcom-msm8916-6.12.1-r2.apk \
     | tar xkzf - -C / --exclude=.PKGINFO --exclude=.SIGN* 2>/dev/null
   ```

   Replace `6.12.1-r2` with the version you downloaded.

4. Reboot.

This is only necessary if you need a newer kernel than what shipped with the image. The image's kernel is already functional.

---

# 16. Troubleshooting

## EDL does not detect the device

First check USB enumeration:

```bash
lsusb
```

Make sure the device actually entered EDL.

Then check whether Linux has bound a serial/modem driver:

```bash
lsmod | grep -E 'qcserial|cdc_acm'
```

You can unload them:

```bash
sudo modprobe -r qcserial
sudo modprobe -r cdc-acm
```

Also check whether `ModemManager` is interfering:

```bash
systemctl status ModemManager
```

Temporarily stop it:

```bash
sudo systemctl stop ModemManager
```

If you are running Fedora or another SELinux-enabled distribution and Docker cannot access the USB device, SELinux may also be involved. The `yonle/edl` documentation notes this possibility and suggests temporarily switching SELinux to permissive mode for troubleshooting:

```bash
sudo setenforce 0
```

After testing, restore enforcing mode:

```bash
sudo setenforce 1
```

Do not leave SELinux permissive unnecessarily.

---

## `adb reboot edl` does not work

Do not assume that every dongle supports:

```bash
adb reboot edl
```

ADB support and EDL reboot commands depend on the stock firmware.

Use the device's documented EDL entry method instead. The postmarketOS wiki guide for Zhihe series dongles is the authoritative reference:

**https://wiki.postmarketos.org/wiki/Zhihe_series_LTE_dongles_(generic-zhihe)#How_to_enter_flash_mode**

---

## `fastboot devices` shows nothing

Check:

```bash
fastboot devices
```

and:

```bash
lsusb
```

If the device is still visible as RNDIS device, it has not successfully transitioned out of EDL.

Repeat the bootloader-transition procedure only after checking that `aboot.mbn` and the expected partition layout belong to the target device.

---

## Device does not boot after flashing

The most common cause is a wrong device tree. Check `/boot/extlinux/extlinux.conf` and verify that the devicetree name matches your board. See [step 14](#14-post-install-fix-the-device-tree-for-non-uz801-boards).

If the device tree is correct, re-verify that all partitions were flashed successfully and that the original device-specific partitions were restored.

---

# Final checklist

Before rebooting, make sure you have:

```
[ ] Complete original eMMC dump
[ ] fsc.bin
[ ] fsg.bin
[ ] modem.bin
[ ] modemst1.bin
[ ] modemst2.bin
[ ] persist.bin
[ ] sec.bin

[ ] Correct aboot.mbn
[ ] Correct GPT
[ ] Correct hyp.mbn
[ ] Correct rpm.mbn
[ ] Correct sbl1.mbn
[ ] Correct tz.mbn
[ ] Correct boot.bin
[ ] Correct rootfs.bin

[ ] fastboot reports the device
[ ] All intended partitions flashed
[ ] Original device-specific partitions restored
[ ] Device tree in /boot/extlinux/extlinux.conf matches the board
```

**Do not start writing the eMMC until the backup files exist.**