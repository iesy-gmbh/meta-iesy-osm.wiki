## Get the Source Code

You can choose between different Releases of the Yocto Project. (see https://wiki.yoctoproject.org/wiki/Releases)  
[Here](https://github.com/iesy-gmbh/meta-iesy-osm/branches/all) you can get an overview, which Releases are currently supported.

In this example LTS Release `scarthgap` is used. If you want to use another one of the supported Releases instead, you need to replace _scarthgap_ in the commands below.

Install the `repo` utility:
```
$ mkdir ~/bin
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ PATH=${PATH}:~/bin
```

Create project directory and download the BSP:
```
$ mkdir imx-yocto-bsp
$ cd imx-yocto-bsp
$ repo init -u https://github.com/iesy-gmbh/yocto-bsp-manifest -b scarthgap -m iesy-osm-imx93.xml
$ repo sync
```