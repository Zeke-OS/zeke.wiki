1. Create a msdos partition table on SD card
2. Create a primary FAT16 partition at 4 MB offset with LBA label
3. `dd if=zeke-rootfs.img of=/dev/sde1`