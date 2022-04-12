The Yocto Project offers the possibility to generate an SDK for your built Image to ease independent developing and testing code that is intended to run on the target hardware.

There are two different SDK variants that can be build: The Standard SDK and the Extensible SDK (eSDK).  
The difference between those two, as well as all the instructions on how to use the SDK are explained in the [Yocto Project SDK Manual](https://www.yoctoproject.org/docs/latest/sdk-manual/sdk-manual.html).

## Build the Standard SDK:
```
$ bitbake iesy-base-image -c populate_sdk
```

## Build the Extensible SDK (eSDK):
```
$ bitbake iesy-base-image -c populate_sdk_ext
```

## Build Results

Build output is located in **`build_iesy-wayland/tmp/deploy/sdk`**.
