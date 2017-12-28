
This is part [[ipartid]]=p17x3HX47

This is TP link router model WDR4300 - https://wiki.openwrt.org/toh/tp-link/tl-wdr4300

# Using

We now run LEDE (OpenWrt fork) firmware, and we run our program on it (in progress).

First install LEDE (see below).

Then cross compilator enviroment from

https://downloads.lede-project.org/snapshots/targets/ar71xx/generic/

https://downloads.lede-project.org/snapshots/targets/ar71xx/generic/openwrt-sdk-ar71xx-generic_gcc-5.5.0_musl.Linux-x86_64.tar.xz

unzip package

go in , make menuconfig , make- to prepare for working
compilation was descripted:
https://lede-project.org/docs/guide-developer/helloworld/chapter1(preparing enviroment)
https://lede-project.org/docs/guide-developer/helloworld/chapter2(compiling)

preparing router to work with usb-stik

instaling modules via opkg
https://medium.com/openwrt-iot/lede-openwrt-setting-up-usb-storage-support-adec9c0d484e

and run a.out

#Running improper version of software with qemu:
LD_LIBRARY_PATH=./ ./tunserver.elf
(so files in this directory - for test usage)

# Changelog

## v0

It used some vendor system.

## v1

It was flashed with OpenWRT.

## v2 
2017-12-28 moving to dd-wrt(too old toolkit)
2017-12-28 moving to LEDE (to have modern toolkit).

Flashing description:
https://wiki.openwrt.org/doc/howto/generic.flashing.tftp

Downloaded from:
https://lede-project.org/toh/hwdata/tp-link/tp-link_tl-wdr4300
