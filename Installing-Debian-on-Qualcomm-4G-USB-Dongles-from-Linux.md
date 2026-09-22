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

# 2. Prepare the EDL container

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

# 3. Install EDL USB permissions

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

For example:

```bash
sudo systemctl stop ModemManager
```

The upstream EDL project specifically recommends preventing `ModemManager` from interfering with EDL devices.

---

# 4. Enter Qualcomm EDL mode

There are several ways to enter EDL. **Use the method appropriate for your exact device.**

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

---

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

# 5. Start the EDL container

Once the dongle is in EDL mode:

```bash
docker start edl
```

Enter the container:

```bash
docker exec -it edl su -l
```

Then:

```bash
cd /mnt
```

From this point onward, the EDL commands in this guide are executed **inside the container**.

You can verify that the EDL tool is available:

```bash
edl --help
```

The upstream EDL tool provides commands for reading partitions, writing partitions, erasing partitions, dumping the complete flash, printing the GPT, and resetting the device.

---

# 6. Back up the entire eMMC

This should be the **first operation that writes nothing to the device**.

Run:

```bash
edl rf /mnt/orig_fw.bin
```

`rf` means read the complete flash into a single file.

On a device with approximately 4 GB of eMMC, expect the resulting file to be around that size.

This may take a while.

When finished, exit the container:

```bash
exit
```

The backup should now exist on the host:

```text
$HOME/shared/orig_fw.bin
```

Verify that it exists:

```bash
ls -lh "$HOME/shared/orig_fw.bin"
```

> [!IMPORTANT]
> Keep this file somewhere safe.
>
> Ideally, make another copy somewhere outside the computer being used for flashing.

---

# 7. Back up device-specific partitions

The complete eMMC image is useful for recovery, but the following partitions also need to be saved individually because they contain device-specific data:

```text
fsc
fsg
modem
modemst1
modemst2
persist
sec
```

Return to the EDL container:

```bash
docker exec -it edl su -l
cd /mnt
```

Then:

```bash
for n in fsc fsg modem modemst1 modemst2 persist sec; do
    edl r "$n" "$n.bin"
done
```

You should now have:

```text
/mnt/
├── orig_fw.bin
├── fsc.bin
├── fsg.bin
├── modem.bin
├── modemst1.bin
├── modemst2.bin
├── persist.bin
└── sec.bin
```

These files should come from **the same physical device** being flashed.

> [!CAUTION]
> Do not restore another person's `modemst`, `persist`, `fsg`, or similar calibration partitions onto your device.
>
> They may contain device-specific radio/calibration information.

---

# 8. Inspect the partition table

Before changing anything, it can be useful to inspect the existing GPT:

```bash
edl printgpt
```

This is particularly useful when working with a device whose partition layout is not documented.

Compare the output with the firmware you intend to install.

> [!IMPORTANT]
> The partition list in this guide is based on the UZ801/MSM8916-style firmware workflow. A different device may use different names or a different layout.

---

# 9. Install the replacement `aboot`

Place the appropriate `aboot.mbn` inside the shared directory.

For example:

```text
$HOME/shared/aboot.mbn
```

Inside the EDL container:

```bash
cd /mnt
```

Write it:

```bash
edl w aboot /mnt/aboot.mbn
```

This replaces the existing Android bootloader with the bootloader supplied by the Linux firmware project.

> [!WARNING]
> **Do not use an arbitrary `aboot.mbn`.**
>
> The bootloader must be intended for the target SoC/device family. A bootloader made for another Qualcomm device is not interchangeable merely because both devices use EDL.

---

# 10. Enter fastboot

For the UZ801/MSM8916 workflow documented by OpenStick projects, the next step is:

```bash
edl e boot
```

followed by:

```bash
edl reset
```

The purpose of erasing `boot` here is not to install Linux yet. On this device family, the modified bootloader uses the missing/erased `boot` partition to enter fastboot instead of attempting to boot the normal OS. This sequence is explicitly used by UZ801/OpenStick flashing projects.

After the reset, the USB device should change from EDL to fastboot.

Check from another terminal:

```bash
fastboot devices
```

You should see a device listed.

> [!NOTE]
> `edl e boot` is an **erase command**. `e` means erase a partition in EDL; it is not a generic EDL command meaning "enter fastboot." It is being used here as a device-specific bootloader transition mechanism.

---

# 11. Flash the new GPT

Place the firmware files inside:

```text
$HOME/shared/
```

For the example Debian image, the files are expected to include:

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

Then flash the partition table:

```bash
fastboot flash partition gpt_both0.bin
```

> [!WARNING]
> Flashing a new GPT changes the device's partition layout.
>
> `gpt_both0.bin` must correspond to the firmware and device being flashed. Do not substitute a GPT from another device.

---

# 12. Flash the bootloader components

Flash the required bootloader partitions:

```bash
fastboot flash aboot aboot.mbn
fastboot flash hyp hyp.mbn
fastboot flash rpm rpm.mbn
fastboot flash sbl1 sbl1.mbn
fastboot flash tz tz.mbn
```

These components are specific to the target platform and firmware.

---

# 13. Flash the Linux kernel and root filesystem

Flash the boot image:

```bash
fastboot flash boot boot.bin
```

For Debian:

```bash
fastboot flash rootfs rootfs.bin
```

Do not flash a root filesystem or boot image from a different firmware target just because it is also called `rootfs.bin` or `boot.bin`.

---

# 14. Restore the original device-specific partitions

The custom firmware replaces the operating-system-related parts of the flash, but the original radio/calibration data should remain associated with the device.

Restore the backups made earlier:

```bash
for n in fsc fsg modem modemst1 modemst2 persist sec; do
    fastboot flash "$n" "$n.bin"
done
```

This is why the individual partition backups were made before flashing.

---

# 15. Reboot

Once all required partitions have been flashed:

```bash
fastboot reboot
```

The device should boot the installed Debian image.

The first boot may take longer than a normal boot.

---

# 16. Debian network configuration

The following values are for the referenced Debian image and are **not universal defaults for every compatible dongle**.

| Setting             | Value           |
| ------------------- | --------------- |
| Wi-Fi SSID          | `4G-UFI-XX`     |
| Wi-Fi password      | `1234567890`    |
| Web/network address | `192.168.100.1` |
| Username            | `user`          |
| Password            | `1`             |

The `XX` portion of the SSID may depend on the particular image/device configuration.

---

# 17. Troubleshooting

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

Use the device's documented EDL entry method instead.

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
```

**Do not start writing the eMMC until the backup files exist.**
