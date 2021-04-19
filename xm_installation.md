## For XM boards ONLY !

```
setenv bootargs 'mem=${osmem:-32M} console=ttyAMA0,115200 panic=20 root=/dev/mtdblock3 rootfstype=squashfs init=/init mtdparts=hi_sfc:256k(boot),64k(env),2048k(kernel),5120k(rootfs),-(rootfs_data)'
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs}; run setargs; sf probe 0; sf read 0x42000000 0x50000 0x200000; bootm 0x42000000'; saveenv

setenv osmem 32M
setenv totalmem 64M
setenv sensor imx307
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254
saveenv

sf probe 0; sf lock 0

mw.b 0x42000000 ff 1000000
tftp 0x42000000 uImage
sf erase 0x50000 0x200000
sf write 0x42000000 0x50000 ${filesize}

mw.b 0x42000000 ff 1000000
tftp 0x42000000 rootfs.squashfs
sf erase 0x250000 0x500000
sf write 0x42000000 0x250000 ${filesize}

reset
```