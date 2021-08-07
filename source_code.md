## Source code

Some of the information has been transferred here - [https://openipc.org/firmware/openipc-2.1/](https://openipc.org/firmware/openipc-2.1/)

-----

### Other notify strings

```
# make help
# make install-deps
# make prepare
# make list-configs
```

```
# Example run it on project root folder
#
PLATFORM=name       make br-linux-{dirclean,rebuild}
PLATFORM=name       make br-rootfs-tar rebuild
#
PLATFORM=name       make br-busybox-{dirclean,rebuild}
PLATFORM=name       make br-bwm-ng-{dirclean,rebuild}
PLATFORM=name       make br-fwprintenv-openipc-{dirclean,rebuild}
PLATFORM=name       make br-gdbserver-lite-{dirclean,rebuild}
PLATFORM=name       make br-gesftpserver-{dirclean,rebuild}
PLATFORM=name       make br-ipctool-{dirclean,rebuild}

PLATFORM=name       make br-libyaml-{dirclean,rebuild}
PLATFORM=name       make br-node-exporter-{dirclean,rebuild}
PLATFORM=name       make br-vtund-openipc-{dirclean,rebuild}
#
PLATFORM=hisilicon  make br-hisi_gpio_scanner-{dirclean,rebuild}
PLATFORM=hisilicon  make br-hisilicon-osdrv-hi3516ev300-{dirclean,rebuild}
PLATFORM=hisilicon  make br-lame-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-libevent-openipc-{dirclean,rebuild}         Version !
PLATFORM=hisilicon  make br-libogg-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-majestic-hi3516ev300-{dirclean,rebuild}
PLATFORM=hisilicon  make br-mbedtls-openipc-{dirclean,rebuild}
PLATFORM=hisilicon  make br-opus-openipc-{dirclean,rebuild}
#
PLATFORM=sigmastar  make br-libhv-openipc-{dirclean,rebuild}
PLATFORM=sigmastar  make br-libsrt-openipc-{dirclean,rebuild}
PLATFORM=sigmastar  make br-majestic-ssc335-{dirclean,rebuild}
PLATFORM=sigmastar  make br-sigmastar-osdrv-ssc335-{dirclean,rebuild}
#
PLATFORM=xiongmai   make br-xiongmai-osdrv-xm530-{dirclean,rebuild}
```

```
# Example run it on output folder
# cd output
# make sdk
```

```
# make BOARD=unknown_unknown_xm530_openipc board-info
#
# make LOADADDR=0x20008000 linux-{dirclean,rebuild}
#
# tag="v21.04.10.3"
#
# git pull
# git push
# git tag ${tag} -m "Jump to ${tag}"
# git push origin --tags
# git push --follow-tags
#
```
