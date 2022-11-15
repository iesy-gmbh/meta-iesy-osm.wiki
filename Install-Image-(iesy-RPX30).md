## Flash Image (eMMC)

We are using [Linux Upgrade Tool](https://opensource.rock-chips.com/wiki_Upgradetool) provided by Rockchip. Alternatively you can use one of the other tools mentioned [here](http://opensource.rock-chips.com/wiki_Tools).  
Make sure to put the Board into [Maskrom Mode](http://opensource.rock-chips.com/wiki_Rockusb) first. (see [[Quick Start Guide|Home#supported-configurations]])

Then run `upgrade_tool` to flash the image.
```
$ cd tmp/deploy/images/iesy-rpx30-eva-mi
```
```
$ sudo ./upgrade_tool ef loader.bin
$ sudo ./upgrade_tool db loader.bin
$ sudo ./upgrade_tool wl 0 iesy-base-image-iesy-rpx30-eva-mi.wic
```

## Flash Image (SD card)

```
$ cd tmp/deploy/images/iesy-rpx30-eva-mi
```
```
$ gunzip -c iesy-base-image-iesy-rpx30-eva-mi.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=sparse
```
(Replace `/dev/sdX` with the actual device name of your SD card)
