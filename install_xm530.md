## For XM vendor boards ONLY with SoC XM530 !!!

### Initial device firmware update

```
## For XM boards ONLY with SoC Hi35{16Ev200,16Ev300,18Ev300} !!!

### Initial device firmware update

```
setenv bootargs 'mem=32M console=ttyAMA0,115200 panic=20 root=/dev/mtdblock3 rootfstype=squashfs init=/init mtdparts=xm_sfc:256k(boot),64k(env),2048k(kernel),5120k(rootfs),-(rootfs_data)'
setenv bootcmd 'sf probe 0; sf read 0x80007fc0 0x50000 0x200000; bootm 0x80007fc0'
saveenv

setenv osmem 32M
setenv totalmem 64M
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254    <= Set you TFTP server IP
saveenv

sf probe 0; sf lock 0

mw.b 0x80007fc0 ff 1000000
tftp 0x80007fc0 uImage
sf erase 0x50000 0x200000
sf write 0x80007fc0 0x50000 ${filesize}

mw.b 0x80007fc0 ff 1000000
tftp 0x80007fc0 rootfs.squashfs
sf erase 0x250000 0x500000
sf write 0x80007fc0 0x250000 ${filesize}

reset
```

P.S. At the moment, video support is in development
