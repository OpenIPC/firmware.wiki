## For Anjoy/Brovotech/Gospell/Uniview boards ONLY with SoC SSC335 !!!

### Initial device firmware update

```
#

setenv bootargs 'mem=${osmem:-32M} console=ttyS0,115200 panic=20 root=/dev/mtdblock3 rootfstype=squashfs init=/init LX_MEM=0x3fe0000 mma_heap=mma_heap_name0,miu=0,sz=0x1C00000 mma_memblock_remove=1 mtdparts=NOR_FLASH:256k(boot),64k(tech),2048k(kernel),5120k(rootfs),-(rootfs_data)'
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs}; run setargs; sf probe 0; sf read 0x21000000 0x50000 0x200000; bootm 0x21000000'
setenv uk 'sf probe 0; mw.b 0x21000000 ff 1000000; tftp 0x21000000 uImage.${soc}; sf erase 0x50000 0x200000; sf write 0x21000000 0x50000 ${filesize}'
setenv ur 'sf probe 0; mw.b 0x21000000 ff 1000000; tftp 0x21000000 rootfs.squashfs.${soc}; sf erase 0x250000 0x500000; sf write 0x21000000 0x250000 ${filesize}'
saveenv

setenv soc ssc335                <= Set you SoC
setenv sensor auto
setenv osmem 32M
setenv totalmem 64M              <= 64M for ssc335
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254    <= Set you TFTP server IP
saveenv

run uk                           <= Flash kernel
run ur                           <= Flash rootfs
reset                            <= Reboot device
```

### Follow-up quick updates

```
run uk; run ur; reset
```

### Notes

After the first flash firmware of the device, please run the **firstboot** command to format the jffs2 partition of the settings.