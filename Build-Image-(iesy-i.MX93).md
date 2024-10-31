## Overview

There are 3 predefined configurations available:

| Distro | Image | Description |  Details |
| ------ | ------ | ------ | ------ |
| iesy-fb | iesy-base-image | Minimal console-only (Framebuffer) | BusyBox; mdev; ash |
| iesy-wayland | iesy-base-image | Supporting [Wayland and XWayland](#how-to-switch-between-wayland-and-xwayland "How to switch between Wayland and XWayland") | Systemd; udev; bash; Weston |
| iesy-x11 | iesy-base-image | Native X11 support | SysVinit; udev; bash; Openbox; xterm |

**We strongly recommend using `iesy-wayland` distro when working with graphical content, as `iesy-x11` is only being provided for compatibility reasons and has not been fully tested.**

Alternatively, you could also use the distributions and images provided by Poky or refer to the resources provided in the other BSP Layers. Or even build your own.  
To retrieve a full list of available Distros and Images run the following commands:
```
$ printf "%s\n" sources/meta-*/conf/distro/*.conf sources/poky/meta-*/conf/distro/*.conf | awk -F/ '{print $NF}' | sed -e 's/\.conf$//'
```
```
$ printf "%s\n" sources/meta*/recipes*/images/*.bb sources/poky/meta*/recipes*/images/*.bb | awk -F/ '{print $NF}' | sed -e 's/\.bb$//'
```

### Tips & Tricks 
#### How to switch between Wayland and XWayland
XWayland is enabled by default. You can change that by modifying `/usr/share/weston-start/xwayland`.
Alternatively you can delete the whole directory
```
root@iesy-rpx30-eva-mi:~# rm /usr/share/weston-start/xwayland
root@iesy-rpx30-eva-mi:~# rmdir /usr/share/weston-start
```
and control XWayland via Weston configuration `/etc/xdg/weston/weston.ini` or Environment file `/etc/default/weston`.

## Setup Environment

This example builds `iesy-base-image` using Distro `iesy-wayland`.  
If you want to use a different Image or Distro, just replace them in the commands below.

First we need to configure the Build Environment. This needs to be done whenever a new shell session is started.  
Set MACHINE variable according to the values from [[this table|home#meta-iesy-osm]]:

```
$ MACHINE=iesy-imx93-eva-mi DISTRO=iesy-wayland source setup-environment build_iesy-wayland
```

When running for the very first time, you might be notified about the NXP EULA. To use i.MX Proprietary software it is necessary to agree to these conditions. For more information about this, please read [here](http://freescale.github.io/doc/release-notes/current/#license).

Running `setup-environment` for the first time will create a new Build Directory. If that has already been run previously for that particular Build Directory, it only prepares the environment, but leaves configuration untouched.  
You can manually change that build configuration later by editing `local.conf`.

Make sure to add _meta-openembedded/meta-oe_, _meta-freescale_ and _meta-iesy-osm_ to your `bblayers.conf`.  
<ins>Note</ins>: This only needs to be done for the first time when a new Build Directory is created.
```
$ bitbake-layers add-layer ../sources/meta-openembedded/meta-oe
$ bitbake-layers add-layer ../sources/meta-freescale
$ bitbake-layers add-layer ../sources/meta-iesy-osm
```

## Start Build

Once you have set up the Environment, build your image:
```
$ bitbake iesy-base-image
```

## Build Results

Build output is located in **`build_iesy-wayland/tmp/deploy/images/iesy-imx93-eva-mi`**

| File | Description |
| ------ | ------ |
| iesy-base-image-iesy-imx93-eva-mi.rootfs.wic.gz | Full Image |
| u-boot-spl.bin-iesy-imx93-eva-mi | U-Boot SPL |
| u-boot-iesy-imx93-eva-mi.bin | U-Boot |
| Image-iesy-imx93-eva-mi.bin | Kernel Image |

### Image file format

The resulted image is created using some build system fragment called "Wic" (OpenEmbedded Image Creator). See here for more information: https://docs.yoctoproject.org/singleindex.html#creating-partitioned-images-using-wic  
There are different [image formats](https://docs.yoctoproject.org/singleindex.html#term-IMAGE_FSTYPES) which are supported by the Yocto Project and provide specific capabilities, e.g. sparse file support (*.wic).

However, the resulted image is compressed (.wic.gz) and can be flashed to the hardware as explained in the following chapters.