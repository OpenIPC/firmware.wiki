## Source code

**At the moment, we are working on creating a high-quality repository with source code.**

**Please be patient because we want to provide a completely beautiful and ready-made project.**

-----

### Quick Start for Hi3516Ev300

```
make prepare
make BOARD=unknown_unknown_hi3516ev300_openipc board-info
make BOARD=unknown_unknown_hi3516ev300_openipc all
```

Execute the commands above and your files will be in the directory **output/images**

-----

### Quick Start for XM530

```
make prepare
make BOARD=unknown_unknown_xm530_openipc board-info
make BOARD=unknown_unknown_xm530_openipc all
```

Execute the commands above and your files will be in the directory **output/images**

-----
### Other notify strings

```
#
# make help
# make install-deps
# make prepare
# make list-configs
#
# make busybox-{dirclean,rebuild}
# make fwprintenv-ng-{dirclean,rebuild}
# make hisi_gpio_scanner-{dirclean,rebuild}
# make hisilicon-osdrv4-{dirclean,rebuild}
# make xiongmai-osdrv-xm530-{dirclean,rebuild}
# make ipctool-{dirclean,rebuild}
# make libevent-mini-{dirclean,rebuild}
# make linux-{dirclean,rebuild}
# make majestic-{dirclean,rebuild}
#
# make BOARD=unknown_unknown_xm530_unknown board-info
# make BOARD=unknown_unknown_xm530_unknown all
#
# cd output ; make sdk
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
