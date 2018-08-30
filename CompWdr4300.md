
This is part [[ipartid]]=p17x3HX47

This is TP link router model WDR4300 - https://wiki.openwrt.org/toh/tp-link/tl-wdr4300

# Using

We now run LEDE (OpenWrt fork) firmware, and we run our program on it (see - [[Build_openwrt]] guide).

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

## installing new packages to sdk

./scripts/feeds update -a
./scripts/feeds install boost

make menuconfig 
make -j4 - to add and compile new packages to sdk

## compiling galaxy
compilling: running script

#!bin/bash

TOOLCHAIN_PATH="/home/michal/lede/openwrt-sdk-ar71xx-generic_gcc-5.5.0_musl.Linux-x86_64/staging_dir/toolchain-mips_24kc_gcc-5.5.0_musl"
TOOLCHAIN_ROOT_PATH="/home/michal/lede/openwrt-sdk-ar71xx-generic_gcc-5.5.0_musl.Linux-x86_64/staging_dir/target-mips_24kc_musl"
export TOOLCHAIN_PATH

export MIPS_CXX="$TOOLCHAIN_PATH/bin/mips-openwrt-linux-g++"
export MIPS_C="$TOOLCHAIN_PATH/bin/mips-openwrt-linux-gcc"
export MIPS_LIB="$TOOLCHAIN_ROOT_PATH/usr/lib"
export MIPS_INCLUDE="$TOOLCHAIN_ROOT_PATH/usr/include"
export MIPS_SODIUM_ROOT="$TOOLCHAIN_ROOT_PATH/usr/"

echo $MIPS_LIB
echo $MIPS_INCLUDE

ls $MIPS_LIB
ls $MIPS_INCLUDE

cmake -DCMAKE_CXX_COMPILER=$MIPS_CXX -DCMAKE_C_COMPILER=$MIPS_C -DBOOST_ROOT=$MIPS_INCLUDE -DBOOST_LIBRARYDIR=$MIPS_LIB  -DSODIUM_ROOT_DIR=$MIPS_SODIUM_ROOT .
#/home/michal/lede/openwrt-sdk-ar71xx-generic_gcc-5.5.0_musl.Linux-x86_64/staging_dir/toolchain-mips_24kc_gcc-5.5.0_musl/bin/mips-openwrt-linux-gcc

#Running improper version of software with qemu:
LD_LIBRARY_PATH=./ ./tunserver.elf
(so files in this directory - for test usage)

but produce error:
/home/michal/galaxy42/depends/backward-cpp/backward.hpp:23:25: fatal error: bits/signum.h: No such file or directory
compilation terminated.

problem is produced by using glibc (lede uses uClib or musl libc)

build not works on some computers (e.g. compHarry)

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


#summary

We can compile galaxy for mips and use it with debian based systems(tested on qemu).
Compilation for lede-wrt is not working

![](https://raw.githubusercontent.com/yedinocommunity/pictures/master/openwrt_galaxy_module.png)

