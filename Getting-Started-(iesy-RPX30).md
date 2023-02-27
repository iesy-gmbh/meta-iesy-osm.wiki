## Get the Source Code

You can choose between different Releases of the Yocto Project. (see https://wiki.yoctoproject.org/wiki/Releases)  
[Here](https://github.com/iesy-gmbh/meta-iesy-osm/branches/all) you can get an overview, which Releases are currently supported.

In this example LTS Release `dunfell` is used. If you want to use another Release instead, you need to replace _dunfell_ with one of the other supported Releases in the commands below.

Install the `repo` utility:
```
$ mkdir ~/bin
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ PATH=${PATH}:~/bin
```

Create your project directory and download the BSP:

```
$ mkdir rk-yocto-bsp
$ cd rk-yocto-bsp
$ repo init -u https://github.com/iesy-gmbh/yocto-bsp-manifest -b dunfell -m iesy-osm-rpx30.xml
$ repo sync
```