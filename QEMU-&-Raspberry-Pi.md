1. [Compile QEMU](http://wiki.osdev.org/Raspberry_Pi_Bare_Bones#Testing_your_operating_system_.28QEMU.29)
2. `make all rootfs` (-j**n** should also work)
3. Run qemu: (add `-S`to wait for GDB)

`    ./bin/qemu-system-arm -kernel /home/hbp/repos/zeke/kernel.elf \`
        `-sd /home/hbp/repos/zeke/zeke-rootfs.img \`
        `-cpu arm1176 -m 256 -M raspi -nographic -serial stdio \`
        `-monitor telnet::4444,server,nowait -d unimp,guest_errors -s`