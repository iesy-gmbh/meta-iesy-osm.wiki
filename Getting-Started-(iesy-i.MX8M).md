## Get the Source Code

You can choose between different Releases of the Yocto Project. (see https://wiki.yoctoproject.org/wiki/Releases)  
The iesy i.MX8M is currently supported in the releases dunfell (EOL) up to Scarthgap (EOL 4/28).

In this example LTS Release `dunfell` is used. If you want to use another one of the supported Releases instead, you need to replace _dunfell_ in the commands below.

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
$ repo init -u https://github.com/iesy-gmbh/yocto-bsp-manifest -b dunfell -m iesy-osm-imx8m.xml
$ repo sync
```