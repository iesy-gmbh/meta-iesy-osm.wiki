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

To put the board in download mode, boot it without any bootable device or by pressing the Recovery-Button on power on. Connect the USB A to your host.

Check for the device:
```
$ sudo dfu-util -l
```

You should see this on your console:
```
Found DFU: [0451:6165] ver=0200, devnum=14, cfg=1, intf=0, path="1-1.1", alt=1, name="SocId", serial="01.00.00.00"
Found DFU: [0451:6165] ver=0200, devnum=14, cfg=1, intf=0, path="1-1.1", alt=0, name="bootloader", serial="01.00.00.00"
```

Now you can flash the bootfiles into RAM:
```
$ sudo dfu-util -R -a bootloader -D tiboot3.bin
```
wait for the board to restart
```
$ sudo dfu-util -R -a tispl.bin -D tispl.bin
$ sudo dfu-util -R -a u-boot.img -D u-boot.img
```
On the target, stop the autoboot by pressing any key. Set the environment for flashing the image:
```
=> setenv dfu_alt_info ${dfu_alt_info_raw}
=> dfu 0 mmc 0
```
The second 0 specifies the mmc-device. If you wish to flash the SD-Card, change to 1.

Flash the entire image that you have build previously to changing the UBOOT_MACHINE variable
```
$ sudo dfu-util -a rawemmc -D iesy-base-image-iesy-am62xx-eva-mi.wic
```
