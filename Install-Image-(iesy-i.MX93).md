## Flash Image (eMMC)

### For iesy i.MX93:

We are using [Universal Update Utility (UUU)](https://github.com/NXPmicro/mfgtools) provided by NXP.  
Make sure to put the Board into Serial Download Mode first. Then follow the instructions below.
```
$ cd tmp/deploy/images/iesy-imx93-eva-mi
```
```
$ sudo uuu -b emmc_all imx-boot iesy-base-image-iesy-imx93-eva-mi.rootfs.wic.gz/*
```

## Flash Image (SD card)

```
$ cd tmp/deploy/images/iesy-imx93-eva-mi
```
```
$ gunzip -c iesy-base-image-iesy-imx93-eva-mi.rootfs.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=fsync
```
(Replace `/dev/sdX` with the actual device name of your SD card)
