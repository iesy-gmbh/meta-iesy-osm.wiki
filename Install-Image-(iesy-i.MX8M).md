## Flash Image (eMMC)

### For iesy i.MX8M Mini:

We are using [Universal Update Utility (UUU)](https://github.com/NXPmicro/mfgtools) provided by NXP.  
Make sure to put the Board into Serial Download Mode first. Then follow the instructions below.
```
$ cd tmp/deploy/images/iesy-imx8mm-eva-mi
```
```
$ sudo uuu -b emmc_all imx-boot-iesy-imx8mm-eva-mi-sd.bin-flash_evk iesy-base-image-iesy-imx8mm-eva-mi.wic.gz/*
```

## Flash Image (SD card)

```
$ cd tmp/deploy/images/iesy-imx8mm-eva-mi
```
```
$ gunzip -c iesy-base-image-iesy-imx8mm-eva-mi.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=fsync
```
(Replace `/dev/sdX` with the actual device name of your SD card)
