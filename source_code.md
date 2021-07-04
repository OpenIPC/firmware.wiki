## Source code

**At the moment, we are working on creating a high-quality repository with source code.**

**Please be patient because we want to provide a completely beautiful and ready-made project.**

-----

### Quick build from sources

Install some packages to system and clone OpenIPC repo

```
sudo apt-get update -y ; sudo apt-get install -y bc build-essential git unzip
git clone --depth=1 https://github.com/OpenIPC/openipc-2.1.git
cd openipc-2.1
```

Run the commands below for your board and your files will end up in the "output/images" directory

**Hi3516Ev200**

```
export PLATFORM=hisilicon 
make prepare
make BOARD=unknown_unknown_hi3516ev200_openipc all
```

**Hi3516Ev300**

```
export PLATFORM=hisilicon
make prepare
make BOARD=unknown_unknown_hi3516ev300_openipc all
```

**Hi3518Ev300**

```
export PLATFORM=hisilicon
make prepare
make BOARD=unknown_unknown_hi3518ev300_openipc all
```

**SSC335**

```
export PLATFORM=sigmastar
make prepare
make BOARD=unknown_unknown_ssc335_openipc all
```

**XM530**

```
export PLATFORM=xiongmai
make prepare
make BOARD=unknown_unknown_xm530_openipc all
```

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
PLATFORM=name       make br-fwprintenv-ng-{dirclean,rebuild}
PLATFORM=name       make br-gesftpserver-{dirclean,rebuild}
PLATFORM=name       make br-libhv-{dirclean,rebuild}
PLATFORM=name       make br-libsrt-{dirclean,rebuild}
PLATFORM=name       make br-libyaml-{dirclean,rebuild}
#
PLATFORM=hisilicon  make br-hisi_gpio_scanner-{dirclean,rebuild}
PLATFORM=hisilicon  make br-hisilicon-osdrv4-{dirclean,rebuild}
#
PLATFORM=sigmastar  make br-sigmastar-osdrv-ssc335-{dirclean,rebuild}
```

```
# Example run it on output folder
# cd output
# make bwm-ng-{dirclean,rebuild}
# make gdbserver-lite-{dirclean,rebuild}
# make xiongmai-osdrv-xm530-{dirclean,rebuild}
# make ipctool-{dirclean,rebuild}
# make libevent-mini-{dirclean,rebuild}
# make majestic-{dirclean,rebuild}
# make node-exporter-{dirclean,rebuild}
# make vtund-lite-{dirclean,rebuild}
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
