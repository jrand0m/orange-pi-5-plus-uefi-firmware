# Orange Pi 5 Plus 32GB: SPI NOR Flashing Guide

## TL;DR

⚠️ **Abandoned U-Boot in favor of EDK2** — U-Boot has no HDMI support, making debugging without UART impossible.

**Key facts:**
- SPI NOR size: 16 MiB (32768 sectors)
- Access via `/dev/mtdblock0` from running system only
- `wl 0` writes to first device in chain (SD → eMMC → NVMe → USB), not SPI
- EDK2 = HDMI output works, U-Boot = blind without UART

**Quick flash sequence:**
```bash
# 1. Measure
sudo blockdev --getsize64 /dev/mtdblock0  # expect 16777216 (16 MiB)

# 2. Erase
sudo dd if=/dev/zero of=/dev/mtdblock0 bs=1M count=16 status=progress && sync

# 3. Flash EDK2
sudo dd if=edk2_loader.img of=/dev/mtdblock0 bs=1M status=progress && sync
```

---

## Device Hierarchy (Critical)

```
Boot priority chain:
SD Card → eMMC → NVMe → USB SSD
         ↑
    wl 0 targets FIRST available, not SPI NOR
```

SPI NOR is separate. Only accessible as `/dev/mtdblock0` from booted Linux.

---

## Recovery: MaskROM Mode

When SPI is corrupted:
1. Power off
2. Hold recovery button
3. Connect USB-C to PC
4. Release button
5. Use `rkdeveloptool` (Linux/Mac) or `RKDevTool` (Windows)

---

## Full Flash Procedure

### Prerequisites
- Orange Pi 5 Plus booted into Linux (Armbian, Debian, etc.)
- EDK2 loader image (verify SHA256)
- Root access

### Step 1: Verify SPI NOR presence
```bash
ls /dev/mtdblock*
# Should show /dev/mtdblock0
```

### Step 2: Measure exact size
```bash
sudo blockdev --getsize64 /dev/mtdblock0
# Output: 16777216 (16 MiB)

sudo blockdev --getsz /dev/mtdblock0
# Output: 32768 (sectors)
```

### Step 3: Erase SPI NOR
```bash
sudo dd if=/dev/zero of=/dev/mtdblock0 bs=1M count=16 status=progress && sync
```

### Step 4: Flash loader
```bash
# Verify image first
sha256sum edk2_loader.img

# Flash
sudo dd if=edk2_loader.img of=/dev/mtdblock0 bs=1M status=progress && sync
```

### Step 5: Flash OS to target drive
```bash
# Identify target
lsblk

# Flash (example: NVMe)
sudo dd if=os_image.img of=/dev/nvme0n1 bs=1M status=progress && sync

# Verify partitions
lsblk
sudo mount /dev/nvme0n1p1 /mnt && ls /mnt
```

---

## The Full Story

December 23, 2025. Orange Pi 5 Plus 32GB on the desk.

I searched for rkdevtoolkit on MacOS, expecting direct SPI NOR write. Forgot eMMC module was installed. Ran `wl 0`. It wrote to eMMC, not SPI — because `wl 0` targets first device in boot chain.

Lesson learned: SPI NOR requires booting into Linux and targeting `/dev/mtdblock0` directly.

Measured flash size with `blockdev --getsz`. Got 32768 sectors = 16 MiB exactly. Earlier dd attempts without proper count hung the system. Kernel blocked on I/O. Ctrl+C useless. Had to find PID in new terminal, `kill -9`, sometimes force reboot via sysrq.

Discovered EDK2 is the right loader for this board. U-Boot works but no HDMI — without UART you're debugging blind. EDK2 gives HDMI output immediately.

Erased NOR with exact 16 MiB count. Flashed EDK2. Board booted with display output. NVMe and eMMC recognized. OS images mount correctly.

The path from "wl 0 wrote to wrong device" to "reliable HDMI boot" took understanding the device hierarchy, measuring before writing, respecting memory boundaries, and choosing the right bootloader.

Board is alive. Lessons recorded.
