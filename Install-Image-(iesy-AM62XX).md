## Flash Image (SD card)

```
$ cd deploy-ti/images/iesy-am62xx-eva-mi
```
```
$ gunzip -c iesy-base-image-iesy-am62xx-eva-mi.rootfs.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=fsync
```
(Replace `/dev/sdX` with the actual device name of your SD card)
