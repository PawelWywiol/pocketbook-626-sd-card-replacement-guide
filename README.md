# PocketBook 626 (Touch Lux 2/3) — Internal SD Card Replacement Guide

## Overview

PocketBook 626 devices use an internal micro SD card as their main storage, containing the Linux-based operating system, applications, and user data. These SD cards are known to fail over time (becoming read-only or corrupted), rendering the device unable to boot (showing an eternal hourglass animation).

This guide documents the complete process of replacing the internal SD card with a new one, using only open-source tools.

## Key Concepts

- The PocketBook firmware checks the **SD card serial number (CID)** at boot via a file called `.freezestatus` on partition 9.
- Simply cloning an image to a new card **will not work** unless the `.freezestatus` file is regenerated for the new card's serial.
- The `.freezestatus` file is a 4-byte cryptographic hash derived from the **device serial number** and the **SD card serial number**.
- USB SD card readers **cannot** expose the real SD card CID/serial — you need a device with a **native/built-in SD card slot** (laptop, Raspberry Pi, SBC, etc.).

## Prerequisites

### Hardware

- A new micro SD card (same size or larger than original — typically 4GB+)
- A computer with a **built-in SD card reader** (laptop SD slot, Raspberry Pi, or similar SBC) — USB readers will NOT work for reading the card serial
- A thin plastic tool for opening the PocketBook (guitar pick, plastic spudger, or old credit card)

### Software

- A Linux machine (physical, VM, or live USB) with `git`, `gcc`, `make`, and `dd`

### Files to Obtain

- **SD card image for PocketBook 626** — available from the MobileRead forums:
  - Main thread: https://www.mobileread.com/forums/showthread.php?t=278728
  - Post #138 by neil_swann80 contains a downloadable image
  - The image typically comes with a text file containing the device serial number (e.g., `YT4517001251004000Y5`)

## Step-by-Step Procedure

### Step 1: Write the SD Card Image

Using `dd` on Linux (replace `/dev/sdX` with your actual device — **be careful not to overwrite the wrong disk**):

```bash
lsblk  # Identify the correct device
dd if=pocketbook_626_image.dd of=/dev/sdX bs=512 conv=sync,notrunc status=progress
```

Verify the partition layout matches the PocketBook structure:

```bash
lsblk /dev/sdX
```

Expected partitions:

| Partition | Size    | Type         | Purpose               |
|-----------|---------|--------------|----------------------|
| p1        | ~48M    | FAT32/FAT16  | User data (books)    |
| p2        | 32M     | FAT16        | Boot                 |
| p3        | ~493M   | Extended     | Container            |
| p5        | 16M     | Linux        | System               |
| p6        | 16M     | Linux        | System               |
| p7        | 34.5M   | Linux        | System               |
| p8        | 244.5M  | Linux        | Main system (OS)     |
| p9        | 98M     | Linux        | Config/freezestatus  |
| p10       | 16M     | Linux        | System               |

### Step 2: Scan the Image for Malware

Before proceeding, verify the image hasn't been tampered with. Install ClamAV on the machine with the SD card:

```bash
sudo apt install -y clamav
sudo systemctl stop clamav-freshclam   # stop daemon to free the lock
sudo freshclam                          # update virus definitions
```

Mount all partitions read-only and scan:

```bash
sudo mkdir -p /mnt/pb{1,2,5,6,7,8,9,10} /mnt/cramfs

# Mount all partitions
for p in 1 2 5 6 7 8 9 10; do
  sudo mount -o ro /dev/mmcblk0p${p} /mnt/pb${p} 2>/dev/null && echo "Mounted p${p}"
done

# Mount the cramfs image (contains most of the OS)
sudo mount -o ro,loop /mnt/pb8/cramfs.img /mnt/cramfs 2>/dev/null && echo "Mounted cramfs"

# Scan everything (-r = recursive, -i = only show infected)
sudo clamscan -r -i /mnt/pb*/ /mnt/cramfs/
```

Additionally, check for common signs of tampering:

```bash
# Look for setuid/setgid binaries (privilege escalation)
find /mnt/pb*/ /mnt/cramfs/ -perm /6000 -type f 2>/dev/null

# Check for SSH keys or backdoor accounts
find /mnt/pb*/ /mnt/cramfs/ -name "authorized_keys" 2>/dev/null
cat /mnt/pb*/etc/passwd 2>/dev/null | grep -v nologin

# Check for unexpected cron jobs
find /mnt/pb*/ /mnt/cramfs/ -path "*/cron*" -type f 2>/dev/null

# Verify monitor.app is a proper ARM binary
file /mnt/pb8/bin/monitor.app

# Hash the main binary and OS image for future reference
sha256sum /mnt/pb8/bin/monitor.app /mnt/pb8/cramfs.img
```

Unmount everything when done:

```bash
sudo umount /mnt/cramfs 2>/dev/null
for p in 1 2 5 6 7 8 9 10; do
  sudo umount /mnt/pb${p} 2>/dev/null
done
```

| Red flag | Why |
|----------|-----|
| Files dated much newer than firmware (2016) | May have been tampered with |
| Unknown executables in `/tmp` or `/var` | Potential malware |
| Modified `monitor.app` or `pocketbook` symlink | Main binary replaced |
| SSH keys or extra user accounts | Backdoor access |
| ClamAV hits | Known malware signatures |

### Step 3: Read the SD Card Serial Number

**This must be done on a device with a native/built-in SD card reader.** The card will appear as `mmcblk0` (not `sd*`).

```bash
# Verify it appears as mmcblk device
lsblk

# Read the serial number
cat /sys/block/mmcblk0/device/serial
```

Example output: `0x8ba016e0`

**Alternative command:**

```bash
sudo udevadm info -a -n /dev/mmcblk0 | grep serial
# Look for ATTRS{serial}=="0x8ba016e0"
```

> **Important:** If the card shows up as `/dev/sdX` instead of `/dev/mmcblk*`, you're using a USB reader, which cannot expose the real serial. Find a device with a native slot.

### Step 4: Get the Device Serial Number

The device serial number (starting with `YT`) should come from the **SD card image**, not your physical PocketBook device. Check:

- The text file that accompanied the image download (e.g., `info.txt`)
- Inside the image: mount partition 8 or 9 and look for `info.txt` or `.def_id`

```bash
sudo mkdir -p /mnt/pb
sudo mount -o ro /dev/mmcblk0p8 /mnt/pb
find /mnt/pb -name "info.txt" -o -name ".def_id" 2>/dev/null
cat /mnt/pb/.def_id
sudo umount /mnt/pb
```

> **Note from successful repairs:** The serial from the image provider's device must be used. The serial of your own PocketBook typically does NOT work. This is because the image was created from a specific device, and the firmware expects the corresponding serial.

### Step 5: Compile the `.freezestatus` Generator (Open Source)

Clone and build the tool from GitHub:

```bash
cd /tmp
git clone https://github.com/spanceac/pocketbook-bootloop-fix.git
cd pocketbook-bootloop-fix/Linux
make
```

This compiles two tools under `Linux/serial/` and `Linux/dicts/`. You only need `serial`.

#### About the Source Code

The `serial` tool is a small, auditable C program (~200 lines) licensed under GPLv3+. It:

- Takes two inputs: device serial number and SD card serial number
- Computes a 4-byte hash using simple integer arithmetic (multiply, XOR, add with fixed constants)
- Writes the 4-byte result to `.freezestatus`
- Performs **no network activity**, **no file reads**, and **no shell execution**

The core algorithm (from `serial.c`):

```c
uint32_t calc_freezestatus(const char* serial_number, uint32_t sd_serial) {
    size_t Length = strlen(serial_number);
    uint32_t status = 0;

    for (size_t i = 0; i != Length; i++)
        status = (61 * status) + serial_number[i];

    status = (0x2D10A39B * (status ^ 0x6ECA1735))
           + (0x51670EDF * (sd_serial ^ 0x3AC19B9E))
           + (0x36DCC025 * status)
           + sd_serial;
    return status;
}
```

Source: https://github.com/spanceac/pocketbook-bootloop-fix

### Step 6: Generate `.freezestatus`

```bash
cd /tmp/pocketbook-bootloop-fix/Linux
./serial/serial --serial_number YT4517001251004000Y5 --sd_serial 0x8ba016e0
```

Replace the values with your actual serial numbers.

Verify the output:

```bash
xxd .freezestatus
# Should show exactly 4 bytes, e.g.:
# 00000000: 0be9 7ae6                                ..z.
```

### Step 7: Copy `.freezestatus` to Partition 9

On the machine with the SD card:

```bash
sudo mkdir -p /mnt/pb9
sudo mount /dev/mmcblk0p9 /mnt/pb9
sudo cp .freezestatus /mnt/pb9/.freezestatus
sudo umount /mnt/pb9
```

If the `.freezestatus` was generated on a different machine, transfer it first:

```bash
scp -i ~/.ssh/your_key user@remote-host:/tmp/pocketbook-bootloop-fix/Linux/.freezestatus /tmp/
```

### Step 8: Open the PocketBook and Insert the SD Card

1. **Power off** the device completely
2. **Remove the back cover:** insert a thin plastic tool (guitar pick, spudger) into the seam between the front and back panels. Work around the edges to unclip the cover. Do not use metal tools.
3. **Locate the internal micro SD card slot** on the PCB
4. **Remove the old card:** push the card forward (into the socket) — it uses a push-to-eject mechanism. The back edge will pop up.
5. **Insert the new card** with the prepared image. Push until it clicks.
6. **Snap the back cover** back into place

Video reference: https://www.youtube.com/watch?v=c7AUData0UA

### Step 9: Boot and Test

Power on the PocketBook. If successful, it should boot normally to the home screen.

### Step 10 (Optional): Resize the User Data Partition

If your new SD card is larger than the original, the user data partition (p1) will remain at its original size (~48MB). The partition is physically the last one on the disk despite being numbered first, so it can be expanded to fill the remaining space.

**Back up partition 1 contents first:**

```bash
sudo mkdir -p /mnt/pb1
sudo mount /dev/mmcblk0p1 /mnt/pb1
sudo cp -a /mnt/pb1/ /tmp/pb1_backup/
sudo umount /mnt/pb1
```

**Note the start sector:**

```bash
sudo fdisk -l /dev/mmcblk0 | grep mmcblk0p1
# Example output: /dev/mmcblk0p1  1009664 1107967  98304  48M  b W95 FAT32
# Note the Start sector (1009664 in this example)
```

**Resize with fdisk:**

```bash
sudo fdisk /dev/mmcblk0
```

Inside fdisk, enter these commands:

```
p          # print table, verify start sector of p1
d          # delete partition
1          # partition number 1
n          # new partition
p          # primary
1          # partition number 1
           # Enter the start sector (use fdisk's default if it matches closely;
           #   it may offer a slightly higher value like 1011712 due to alignment
           #   with the extended partition boundary — this is fine)
           # press Enter for last sector default (end of disk)
t          # change type
1          # partition 1
b          # W95 FAT32
w          # write and exit
```

> **Note:** If fdisk says "Value out of range" for the original start sector, accept the default value it offers. The difference is ~1MB and doesn't matter since you're reformatting.

> If fdisk asks "Do you want to remove the signature?" answer **N** (no).

**Format and restore contents:**

```bash
sudo mkfs.vfat -F 32 /dev/mmcblk0p1
sudo mount /dev/mmcblk0p1 /mnt/pb1
sudo cp -a /tmp/pb1_backup/* /mnt/pb1/ 2>/dev/null
sudo umount /mnt/pb1
```

> **Note:** Some files with Cyrillic filenames from the original Russian demo content may fail to copy to FAT32 — this is harmless. The `2>/dev/null` suppresses these errors.

**Verify the new size:**

```bash
lsblk /dev/mmcblk0 | grep mmcblk0p1
# Should show the full remaining size (e.g., ~29GB on a 32GB card)
```

### Step 11 (Optional): Update Firmware and Install KOReader

After booting, you can:

1. Connect to WiFi and update the firmware via Settings → About → Software Update
2. Install **KOReader** (https://github.com/koreader/koreader) for an open-source reading experience with better PDF handling, customization, and multi-format support

## Troubleshooting

### Device shows hourglass animation forever

- The `.freezestatus` file is incorrect. Verify:
  - You used the serial number from the **image** (not your device)
  - You used the correct SD card serial from a native reader (not USB)
  - The `.freezestatus` file is exactly 4 bytes
  - It's on partition 9

### Touchscreen doesn't work after boot

- The image may be for a different board revision. PocketBook 626 has multiple revisions (e.g., PB626-1.6, PB626-1.9) with different screens (ED060XD4U2 vs ED060XH7) that require different waveform `.wbf` files. You need an image matching your board revision.

### Cannot read SD card serial

- Use a device with a **native/built-in** SD card slot (laptop, Raspberry Pi, etc.)
- USB card readers expose themselves as SCSI devices and hide the CID
- On Linux, the card must appear as `/dev/mmcblk*`, not `/dev/sd*`

## Key Resources

- **GitHub guide:** https://github.com/ciganzelezo/PocketBook-626-replace-internal-storage
- **Freezestatus generator (open source):** https://github.com/spanceac/pocketbook-bootloop-fix
- **MobileRead main thread:** https://www.mobileread.com/forums/showthread.php?t=278728
- **linux-sunxi wiki:** https://linux-sunxi.org/PocketBook_Touch_Lux_2_(626)
- **PocketBook 840 replacement guide (similar process):** http://luator.de/linux/2019/11/23/pocketbook-replace-memory.html
- **KOReader:** https://github.com/koreader/koreader
- **Disassembly video:** https://www.youtube.com/watch?v=c7AUData0UA

## Credits

This guide was compiled from the work of numerous MobileRead forum contributors, primarily **nhedgehog**, **m4mmon**, **zledas**, **loki12345**, **fyncy**, **neil_swann80**, **spanceac**, and **ciganzelezo**.
