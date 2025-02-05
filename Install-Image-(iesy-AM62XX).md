## Flash Image (SD card)

```
$ cd deploy-ti/images/iesy-am62xx-eva-mi
```
```
$ gunzip -c iesy-base-image-iesy-am62xx-eva-mi.rootfs.wic.gz | sudo dd of=/dev/sdX bs=1M status=progress conv=fsync
```
(Replace `/dev/sdX` with the actual device name of your SD card)

## Flash Image (eMMC)

To flash the Image to the eMMC, you need either a SD-Card with the Image flashed to it as well as the wic.gz file, or you need to build u-boot with the dfu_defconfig. 

### With SD Card

Boot the board from the SD card. If the image is present as a file on the card, you can boot to Linux and flash the Image like flashing the SD card:
```
$ gunzip -c iesy-base-image-iesy-am62xx-eva-mi.rootfs.wic.gz | sudo dd of=/dev/mmcblk0 bs=1M status=progress conv=fsync
```
Make sure to write to mmcblk0, as mmcblk1 is your SD card.

### With DFU-Util

To flash the eMMC directly from a host, build u-boot with the dfu_defconfig. To do so, add the following line to the iesy-am62xx-eva-mi-k3-r5.conf, located in sources/meta-iesy-osm/conf/machine/
```
UBOOT_MACHINE = "am62x_evm_r5_usbdfu_defconfig
```

Build the entire image:
```
$ bitbake iesy-base-image
```

The output files are located in build_iesy-wayland/deploy-ti/, you need tiboot3.bin, tispl.bin and u-boot.img.

To put the board in download mode, boot it without any bootable device or by pressing the Recovery-Button on power on.
