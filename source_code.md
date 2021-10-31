## Source code

Some of the information has been transferred here - [https://openipc.org/firmware/openipc-2.1/](https://openipc.org/firmware/openipc-2.1/)

-----

### Other notify strings

```
make help
make install-deps
make prepare
make list-configs
cd output ; make sdk
```

```
# Example run it on project root folder
#
PLATFORM=name       make br-linux-{dirclean,rebuild}
PLATFORM=name       make br-rootfs-{squashfs,tar}
#
PLATFORM=name       make br-busybox-{dirclean,rebuild}
PLATFORM=name       make br-bwm-ng-{dirclean,rebuild}
PLATFORM=name       make br-fwprintenv-openipc-{dirclean,rebuild}
PLATFORM=name       make br-gdbserver-lite-{dirclean,rebuild}
PLATFORM=name       make br-gesftpserver-{dirclean,rebuild}
PLATFORM=name       make br-ipctool-{dirclean,rebuild}
PLATFORM=name       make br-libyaml-{dirclean,rebuild}
PLATFORM=name       make br-motors-{dirclean,rebuild}
PLATFORM=name       make br-node-exporter-{dirclean,rebuild}
PLATFORM=name       make br-vtund-openipc-{dirclean,rebuild}
#
PLATFORM=hisilicon  make br-fdk-aac-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-hisi_gpio_scanner-{dirclean,rebuild}
PLATFORM=hisilicon  make br-hisilicon-osdrv-hi3516cv500-{dirclean,rebuild}
PLATFORM=hisilicon  make br-hisilicon-osdrv-hi3516ev300-{dirclean,rebuild}
PLATFORM=hisilicon  make br-lame-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-libcurl-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-libevent-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-libogg-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-majestic-hi3516cv500-{dirclean,rebuild}
PLATFORM=hisilicon  make br-majestic-hi3516ev300-{dirclean,rebuild}
PLATFORM=hisilicon  make br-mbedtls-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-opus-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-uacme-openipc-{dirclean,rebuild}
#
PLATFORM=novatek    make br-novatek-osdrv-nt9856x-{dirclean,rebuild}
#
PLATFORM=sigmastar  make br-libhv-openipc-{dirclean,rebuild}
PLATFORM=sigmastar  make br-libsrt-openipc-{dirclean,rebuild}
PLATFORM=sigmastar  make br-majestic-ssc335-{dirclean,rebuild}
PLATFORM=sigmastar  make br-sigmastar-osdrv-ssc335-{dirclean,rebuild}
#
PLATFORM=xiongmai   make br-xiongmai-osdrv-xm530-{dirclean,rebuild}
```

