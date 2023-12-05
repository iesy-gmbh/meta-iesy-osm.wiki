## Flash Image (eMMC)

We are using [Linux Upgrade Tool](https://github.com/rockchip-linux/rkbin/tree/master/tools) provided by Rockchip. Alternatively you can use one of the other tools mentioned [here](http://opensource.rock-chips.com/wiki_Tools).  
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
$ gunzip -c iesy-base-image-iesy-rpx30-eva-mi.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=fsync
```
(Replace `/dev/sdX` with the actual device name of your SD card)

## Troubleshooting

Should the PX30 not enter the RockUSB or MaskROM mode, you need to clear the eMMC or skip it.

### from U-Boot
If the Board boots into U-Boot, you can clear the eMMC from there. This will remove U-Boot and the preloader, so the PX30 falls back into MaskROM.

```
$ mmc erase 0 0xe90000
```

### other
Should the PX30 be unable to load even U-Boot, but still does not enter MaskROM mode, you can skip the eMMC in the boot process as described in the errata sheet (3.1) (see [[Errata Sheet|Home#supported-configurations]])