# Install on a Qualcomm 4G USB Dongle

This guide covers installing `tssniff` on an MSM8916-based 4G USB dongle running Debian.

It is written for the Zhihe series dongles (UZ801 v3 and similar), but should also apply to other MSM8916 devices using the same Debian setup.

<img width="960" height="505" alt="image" src="https://github.com/user-attachments/assets/55e6c786-d041-4aad-944f-1c4b7a529026" />

> [!CAUTION]
>
> **USB power:** Do not power the LTE dongle directly from the DVB-T2 STB's USB port. The dongle may draw up to approximately 2 A at 5 V, which can exceed the available USB power capacity of some STBs.
>
> Use a separate 5 V USB power supply and isolate the STB's VBUS from the dongle's VBUS. The STB should provide the USB data connection only.
>
> ```text
>                         LTE dongle
>                             |
>                       USB female
>                        +----+----+
>                        |         |
>                    VBUS + GND   D+ + D- + GND
>                    POWER ONLY   DATA ONLY
>                        |         |
>                        v         v
>                   5 V power     DVB-T2 STB
>                    supply       USB port
> ```
>
> Wiring:
>
> * Power-only male: VBUS + GND
> * Data-only male: D+ + D- + GND
> * STB VBUS: isolated from the dongle's VBUS
> * Ground: shared between the external power supply, dongle, and STB
>
> Do not connect the external 5 V supply to the STB's VBUS.

## Requirements

Before starting, make sure you have:

* An MSM8916-based 4G USB dongle
* Debian already installed on the dongle
* SSH access to the dongle
* Network access from the dongle
* Go 1.20 or later on the build machine
* `scp` and `ssh`
* `dosfstools`
* `fuse3`

If Debian has not been installed yet, follow:

[Installing Debian on Qualcomm 4G USB Dongles from Linux](https://github.com/Yonle/tssniff/wiki/Installing-Debian-on-Qualcomm-4G-USB-Dongles-from-Linux)

That guide covers EDL mode, firmware backup, bootloader flashing, and installing Debian to eMMC.

Before continuing, make sure you can SSH into the dongle and run:

```sh
apt update
```

## Build tssniff

Build the ARM64 binary on your PC:

```sh
env GOARCH=arm64 CGO_ENABLED=0 go build -o tssniff.arm64
```

`CGO_ENABLED=0` produces a statically linked binary, avoiding glibc compatibility issues between the build machine and the dongle.

To build directly on the dongle instead:

```sh
go build -o tssniff .
```

## Install tssniff

Copy the binary and helper script to the dongle:

```sh
scp tssniff.arm64 gadget.sh yonle@192.168.100.1:
```

Replace the username and IP address as required.

SSH into the dongle:

```sh
ssh yonle@192.168.100.1
```

Install the files:

```sh
sudo cp tssniff.arm64 /usr/local/bin/tssniff
sudo cp gadget.sh /usr/local/bin/gadget.sh
sudo chmod +x /usr/local/bin/tssniff /usr/local/bin/gadget.sh
```

`tssniff` must be available as `tssniff` in `PATH`.

`gadget.sh` prepares the backing storage, starts `tssniff`, and configures the USB mass-storage gadget.

## Configure network access

`Tssniff` needs the dongle's USB controller for the mass-storage gadget. The existing USB tethering and serial console will therefore be disabled later.

Set up another way to access the dongle before doing that.

### Wi-Fi hotspot

```sh
sudo nmcli dev wifi hotspot \
    ifname wlan0 \
    ssid tssniff \
    password "changeme"
```

### Connect to an existing Wi-Fi network

```sh
sudo nmcli dev wifi connect "YourSSID" password "YourPassword"
```

### Use the cellular connection

If the modem has an active data connection, keep the cellular interface enabled and use its IP address for SSH.

From another machine, verify that the dongle is still reachable:

```sh
ssh yonle@<new-ip>
```

Do not continue until this works.

## Install runtime dependencies

```sh
sudo apt update
sudo apt install dosfstools fuse3
```

## Disable the existing USB gadget

Disable the USB serial console:

```sh
sudo systemctl disable --now getty@ttyGS0
```

Disable the existing USB gadget:

```sh
sudo systemctl disable --now msm8916-usb-gadget
```

These services use the same USB controller that `tssniff` needs for its mass-storage gadget.

After this step, USB tethering and USB serial access will no longer be available. Use the network connection configured above instead.

## Apply the kernel workaround

`cpuidle.off=1` is required for reliable operation with the affected MSM8916 kernel configuration.

Without it, the kernel may enter a problematic deep idle state and eventually hit an RCU stall while the storage device is idle.

Edit the kernel command line:

```sh
sudo nano /boot/extlinux/extlinux.conf
```

Add `cpuidle.off=1` to the `append` line:

```text
append earlycon root=PARTUUID=... console=ttyMSM0,115200 no_framebuffer=true usbcore.autosuspend=-1 cpuidle.off=1 rw rootwait
```

Save the file and reboot:

```sh
sudo reboot
```

After reboot, verify that the parameter is active:

```sh
cat /proc/cmdline | grep cpuidle.off=1
```

The command must return `cpuidle.off=1`.

If it does not, do not continue until the boot configuration is corrected.

See [[Kernel stability](https://chatgpt.com/c/6ab6ebde-b058-83ec-9b32-9f73a3b10074#kernel-stability)](#kernel-stability) for details about the underlying issue.

## Enable automatic startup

Create `/etc/rc.local` with the `gadget.sh` startup command:

```sh
sudo tee /etc/rc.local > /dev/null <<'EOF'
#!/bin/sh -e
gadget.sh start
exit 0
EOF
```

Make it executable:

```sh
sudo chmod +x /etc/rc.local
```

If `/etc/rc.local` already exists, add:

```sh
gadget.sh start
```

before `exit 0`.

At boot, `gadget.sh` will:

1. Create the sparse backing image if necessary.
2. Start `tssniff`.
3. Wait for `/mnt/tsdisk/disk.img`.
4. Configure the USB mass-storage gadget with the image as LUN 0.

## Start the gadget and test the STB

Reboot the dongle:

```sh
sudo reboot
```

After boot, verify that the gadget is running:

```sh
sudo gadget.sh status
```

Check that a UDC is bound:

```sh
cat /sys/kernel/config/usb_gadget/tsdisk/UDC
```

A UDC name should be displayed.

Connect the dongle to the DVB-T2 STB using the separated power/data cable:

* Connect the data-only USB plug to the STB.
* Connect the power-only USB plug to a separate 5 V power supply.

The STB should detect the dongle as USB storage.

Some STBs may take several seconds to initialize the storage device.

Once the STB recognizes the storage, start a recording.

From another machine on the network:

```sh
mpv http://<dongle-ip>:6969/stream
```

The stream should begin when the STB starts writing the recording.

## Verify the installation

Check the kernel command line:

```sh
cat /proc/cmdline | grep cpuidle.off=1
```

Check the service status:

```sh
sudo gadget.sh status
```

Check the USB gadget:

```sh
cat /sys/kernel/config/usb_gadget/tsdisk/UDC
```

Check the FUSE backing file:

```sh
ls -la /mnt/tsdisk/disk.img
```

Check for RCU stalls:

```sh
dmesg -T | grep -i "rcu_preempt"
```

## Kernel stability

The `cpuidle.off=1` requirement is related to an MSM8916 kernel issue involving the broadcast timer and preemptible RCU.

A typical failure looks like:

```text
rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
rcu: rcu_preempt kthread starved for 9319 jiffies!
rcu: Unless rcu_preempt kthread gets sufficient CPU time, OOM is now expected behavior.
```

The observed stack trace points through `tick_check_broadcast_expired` and `cpu_idle_poll`.

When the stall occurs, the USB gadget and FUSE layers can stop responding. The STB then sees the storage device stop responding and aborts the recording.

## Troubleshooting

### `gadget.sh status` reports "no UDC found"

Check whether the kernel exposes a USB Device Controller:

```sh
ls /sys/class/udc/
```

If the directory is empty, verify that the kernel has USB gadget support enabled, including:

```text
CONFIG_USB_CONFIGFS
CONFIG_USB_LIBCOMPOSITE
```

### The STB does not detect the storage

Check the gadget:

```sh
cat /sys/kernel/config/usb_gadget/tsdisk/UDC
```

It should show the UDC name.

Also verify:

* The dongle is powered by the external 5 V supply.
* The STB VBUS is isolated.
* D+ and D- are connected correctly.
* The gadget is already running before connecting it to the STB.

Some STBs may initialize the storage more reliably after rebooting with the gadget already connected.

### The stream is delayed

Check that the FUSE mount is using direct I/O.

`tssniff` enables `DirectMount` and `FOPEN_DIRECT_IO` to avoid excessive page-cache buffering.

If those settings are missing, verify that the installed binary is up to date.

### RCU stalls still occur

Check the active kernel command line:

```sh
cat /proc/cmdline
```

If `cpuidle.off=1` is missing, the workaround is not active.

Check the boot configuration and do not run long recordings until the parameter is present.

## Uninstall

Stop the gadget:

```sh
sudo gadget.sh stop
```

Restore the normal USB services:

```sh
sudo systemctl enable --now getty@ttyGS0
sudo systemctl enable --now msm8916-usb-gadget
```

Remove the installed files:

```sh
sudo rm /usr/local/bin/tssniff
sudo rm /usr/local/bin/gadget.sh
```

Remove the `gadget.sh start` line from `/etc/rc.local`.

Reboot:

```sh
sudo reboot
```

The dongle will return to its normal USB tethering and serial-console configuration.