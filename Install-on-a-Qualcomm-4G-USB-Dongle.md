# Install on a Qualcomm 4G USB Dongle

This guide covers installing `tssniff` on an MSM8916-based 4G USB dongle running Debian. It is written for the Zhihe series dongles (UZ801 v3 and similar), but should apply to any MSM8916 device with the same Debian setup.

## Requirements

### Device and base system

The dongle **must already have Debian installed**. This guide assumes a working Debian system on the dongle with network access and SSH. If you have not installed Debian yet, follow the wiki first:

**[Installing Debian on Qualcomm 4G USB Dongles from Linux](https://github.com/Yonle/tssniff/wiki/Installing-Debian-on-Qualcomm-4G-USB-Dongles-from-Linux)**

That guide covers entering EDL mode, backing up the original firmware, flashing the bootloader, and writing the Debian rootfs to eMMC. Come back here once you can `ssh` into the dongle and run `apt update` successfully.

### Mandatory kernel command line: `cpuidle.off=1`

**`tssniff` will not work reliably on the dongle without `cpuidle.off=1` on the kernel command line. This is not optional.**

MSM8916 kernels with `CONFIG_PREEMPT_RCU=y` have a broadcast-timer delivery bug in the deep cpuidle path. When the system goes idle — which happens the moment the STB pauses writing — the kernel stalls:

```
rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
rcu: rcu_preempt kthread starved for 9319 jiffies!
rcu: Unless rcu_preempt kthread gets sufficient CPU time, OOM is now expected behavior.
```

The stall freezes the USB gadget and FUSE layers. The STB sees the storage device stop responding, aborts the recording, and you lose the capture. This is a kernel bug, not a `tssniff` bug, but it is fatal to the use case.

`cpuidle.off=1` prevents the CPU from entering the problematic deep idle state. Without it, the dongle will work for a few minutes and then freeze mid-recording. **Apply it before running `tssniff` for the first time.**

How to apply it is covered in [step 7](#7-add-the-kernel-command-line-workaround). Confirm it is active with:

```sh
cat /proc/cmdline | grep cpuidle.off=1
```

If that returns nothing, stop and fix it before continuing. See [Kernel stability notes](#kernel-stability-notes) for the permanent kernel-rebuild alternative.

### Host machine (for building)

- Go 1.20 or later
- `scp` and `ssh`

### Dongle runtime dependencies

- `dosfstools` (for `mkfs.fat`)
- `fuse3` (for the FUSE mount)
- Network access (WiFi hotspot or station mode)

## 1. Build tssniff

On your PC, cross-compile for ARM64:

```sh
env GOARCH=arm64 CGO_ENABLED=0 go build -o tssniff.arm64
```

The `CGO_ENABLED=0` is required because the dongle's glibc may not match your build host. The resulting binary is statically linked and runs on any ARM64 Linux.

If you are building directly on the dongle (slower, but works):

```sh
go build -o tssniff .
```

## 2. Copy to the dongle

```sh
scp tssniff.arm64 gadget.sh yonle@192.168.100.1:
```

Replace `yonle` and `192.168.100.1` with your username and the dongle's address. If you are already SSH'd in, you can also use `scp` from another terminal or `rsync`.

## 3. Install the binaries

```sh
ssh yonle@192.168.100.1
sudo cp tssniff.arm64 /usr/local/bin/tssniff
sudo cp gadget.sh /usr/local/bin/gadget.sh
sudo chmod +x /usr/local/bin/tssniff /usr/local/bin/gadget.sh
```

The binary must be named `tssniff` in `PATH`. `gadget.sh` is the wrapper that prepares the fake disk, starts tssniff, and configures the USB gadget.

## 4. Configure network

**You will lose USB tethering and USB serial access in the next step.** Before proceeding, configure the dongle so it remains reachable over the network. Pick one:

**Option A — WiFi hotspot.** Use `nmcli` or `hostapd` to create an AP. The dongle becomes a WiFi router you can connect to.

```sh
sudo nmcli dev wifi hotspot ifname wlan0 ssid tssniff password "changeme"
```

**Option B — Join an existing WiFi network.** Connect the dongle as a station.

```sh
sudo nmcli dev wifi connect "YourSSID" password "YourPassword"
```

**Option C — Keep the 4G modem running.** If the dongle has an active SIM and data connection, it will keep its IP on the mobile interface.

Verify you can still reach the dongle over the network before continuing. From another machine:

```sh
ssh yonle@<new-ip>
```

If you cannot reach it, do not proceed — you will brick your access to the device.

## 5. Disable the stock USB gadget and serial console

The stock firmware uses the USB port for RNDIS tethering and a serial console. The mass-storage gadget that tssniff creates needs exclusive access to the same USB controller. Disable both:

```sh
sudo systemctl disable --now getty@ttyGS0
sudo systemctl disable --now msm8916-usb-gadget
```

- `getty@ttyGS0` is the serial console over USB.
- `msm8916-usb-gadget` is the RNDIS/ACM gadget that provides USB tethering.

After this, the USB port is free for tssniff's mass-storage gadget. **This is why network access is required before this step.**

## 6. Install remaining packages

```sh
sudo apt update
sudo apt install dosfstools
```

Ensure the dongle has network connectivity for this. If you disabled USB tethering before this step and have no WiFi, you will not be able to install `dosfstools`. Do this step first if you are unsure.

## 7. Add the kernel command-line workaround

**This step is mandatory.** Without `cpuidle.off=1`, the dongle will freeze under load within minutes. See the [requirement section](#mandatory-kernel-command-line-cpuidleoff1) for the mechanism.

Edit the kernel command line:

```sh
sudo nano /boot/extlinux/extlinux.conf
```

Append `cpuidle.off=1` to the `append` line. The result should look like:

```
append earlycon root=PARTUUID=... console=ttyMSM0,115200 no_framebuffer=true usbcore.autosuspend=-1 cpuidle.off=1 rw rootwait
```

Save and exit. This takes effect on the next reboot.

Confirm after reboot:

```sh
cat /proc/cmdline | grep cpuidle.off=1
```

If it is present, the requirement is satisfied. If not, the bootloader is reading a different file; check `/boot/extlinux/extlinux.conf` and any other boot config on the system, and do not proceed until this check passes.

## 8. Enable auto-start

Add the startup command to `/etc/rc.local`:

```sh
echo "gadget.sh start" | sudo tee -a /etc/rc.local
```

This runs `gadget.sh start` on every boot. The script:

1. Creates the sparse backing image if it does not exist.
2. Starts tssniff in the background.
3. Waits for the FUSE file `/mnt/tsdisk/disk.img` to appear.
4. Configures the USB mass-storage gadget with that file as LUN 0.

If `/etc/rc.local` does not exist on your system, create it with a shebang and make it executable:

```sh
sudo tee /etc/rc.local > /dev/null <<'EOF'
#!/bin/sh -e
gadget.sh start
exit 0
EOF
sudo chmod +x /etc/rc.local
```

## 9. Reboot and test

```sh
sudo reboot
```

After reboot, the dongle comes up as a USB mass-storage device. Plug it into your DVB-T2 STB.

**First-time detection may take a few seconds.** The STB needs to see the device, parse the MBR, mount the FAT32 partition, and create its first recording file. Give it 10–20 seconds. Once the STB shows a "USB storage" icon or equivalent, it is ready.

To verify the stream from another machine on the network:

```sh
mpv http://<dongle-ip>:6969/stream
```

Start a recording on the STB. The stream should begin flowing within a second or two.

## Verifying the installation

```sh
# Is cpuidle.off=1 active? (MANDATORY CHECK)
cat /proc/cmdline | grep cpuidle.off=1

# Is tssniff running?
sudo gadget.sh status

# Is the gadget bound?
cat /sys/kernel/config/usb_gadget/tsdisk/UDC

# Is the FUSE file present?
ls -la /mnt/tsdisk/disk.img

# Any kernel stalls?
dmesg -T | grep -i "rcu_preempt"
```

If the first check returns nothing, the system will freeze under load. Fix it before doing anything else.

## Kernel stability notes

The `cpuidle.off=1` requirement exists because of a specific interaction between `CONFIG_PREEMPT_RCU=y` and the MSM8916 broadcast-timer implementation. Without the workaround, the kernel stalls when the system goes idle:

```
rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
rcu: rcu_preempt kthread starved for 9319 jiffies!
rcu: Unless rcu_preempt kthread gets sufficient CPU time, OOM is now expected behavior.
```

with a stack trace pointing at `tick_check_broadcast_expired` inside `cpu_idle_poll`. The stall freezes the USB gadget and FUSE layers. The STB sees the storage device stop responding and aborts the recording.

### Alternatives to `cpuidle.off=1`

**Rebuild the kernel with `CONFIG_PREEMPT_NONE=y`.** This is the permanent fix. In `.config`:

```
# CONFIG_PREEMPT is not set
# CONFIG_PREEMPT_RCU is not set
CONFIG_TREE_RCU=y
```

A recorder has no need for preemptible RCU. If you can rebuild and reflash the kernel, this eliminates the stall entirely and removes the need for the command-line workaround. Until then, `cpuidle.off=1` is required.

**Raise the RCU stall timeout as a supplementary mitigation.** `CONFIG_RCU_CPU_STALL_TIMEOUT=60` and `CONFIG_RCU_EXP_CPU_STALL_TIMEOUT=60` do not fix the timer delivery. They stop the kernel from logging itself to death and give the grace period more time to complete. This is not a substitute for `cpuidle.off=1`; it only makes the failure mode less severe if the workaround is somehow not active.

## Troubleshooting

### `gadget.sh status` says "no UDC found"

The USB Device Controller is not exposed. Check:

```sh
ls /sys/class/udc/
```

If empty, the kernel does not have a gadget-capable USB controller configured. Ensure `CONFIG_USB_CONFIGFS` and `CONFIG_USB_LIBCOMPOSITE` are enabled.

### `Bus error` after starting tssniff

This is a `SIGBUS`, usually from the kernel's `splice()` path on a FUSE connection. `tssniff` sets `DisableSplice: true` to avoid it. If you still see it, check that you are running the latest build. The fix is a `MountOptions` flag, not a runtime option.

### STB does not detect the storage

- Verify the gadget is bound: `cat /sys/kernel/config/usb_gadget/tsdisk/UDC` should show a UDC name.
- Check the STB's USB port. Some STBs only provide enough power on one port.
- Wait longer. First-time detection on some STBs takes 30 seconds.
- Reboot the STB with the dongle already plugged in.

### Stream is not live (laggy)

If the stream lags by tens of seconds, the FUSE write path is falling back to the page cache. Check that `DirectMount` and `FOPEN_DIRECT_IO` are set. `tssniff` sets both unconditionally; if they are missing, the binary is stale.

### RCU stalls still appear

`cpuidle.off=1` did not take effect. Verify:

```sh
cat /proc/cmdline
```

If `cpuidle.off=1` is not in the output, the bootloader is reading a different file than the one you edited. Check `/boot/extlinux/extlinux.conf` and any other boot config on the system. Do not run recordings until this is resolved.

## Uninstall

```sh
sudo gadget.sh stop
sudo systemctl enable --now getty@ttyGS0
sudo systemctl enable --now msm8916-usb-gadget
sudo rm /usr/local/bin/tssniff /usr/local/bin/gadget.sh
```

Remove the `gadget.sh start` line from `/etc/rc.local`. Reboot. The dongle returns to its stock USB tethering and serial console behavior.

`cpuidle.off=1` can be left in place or removed; leaving it does no harm.