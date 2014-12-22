1. [Compile QEMU](http://wiki.osdev.org/Raspberry_Pi_Bare_Bones#Testing_your_operating_system_.28QEMU.29)
2. `make all rootfs` (-j**n** should also work)
3. `qemu-system-arm -kernel kernel.elf -cpu arm1176 -m 256 -M raspi -nographic -serial stdio -monitor telnet::4444,server,nowait -d unimp,guest_errors -s -sd zeke-rootfs.img -D ./qemu.log`, add `-S` to wait for GDB