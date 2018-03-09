[WIP] work in progress.

# Compilation
(Example for android-armv7-a)
* Download **libsodium** `git clone https://github.com/jedisct1/libsodium.git`
* Run **autogen** `./autogen.sh`
* Set ANDROID_NDK_HOME `export ANDROID_NDK_HOME=(NDK_ROOT)`
* Now you must run `./dist-build/android-armv7-a.sh` (I use armv7. You can use other version. You find available version in _dist-build folder_)
* In QT add lines:
* * `LIBS += -L(SODIUM_ROOT)/libsodium-android-armv7-a/lib -lsodium /*example for armv7-a*/`
* * `ANDROID_EXTRA_LIBS *= (SODIUM_ROOT)/libsodium-android-armv7-a/lib/libsodium.so`
# Problems 
### with compilation (Propably you dont have set compilator in android-armv7-a.sh)
(Example for android-armv7-a)
* Open **dist-build/android-armv7-a.sh** in editor e.g `vim dist-build/android-armv7-a.sh`
* Add compiler compatible with the version (You find this in (NDK_ROOT)/toolchains) e.g `CC="arm-linux-androideabi-gcc"`
* Edit file **HOST_COMPILER** e.g `HOST_COMPILER=arm-linux-androideabi` as above
* Now you can run `./dist-build/android-armv7-a.sh`
## In QT
### if you have problem `undefined reference to 'std::logic_error::logic_error(char const*)'` 
* in **QT** in *.pro file add line:
`LIBS += -L/(NDK_ROOT)/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a -lc++_shared  /*example for armeabi-v7a*/`

### if you have problem with run apk, propably miss **libc++_shared.so**:
(you can check problem in `./adb logcat`)
* in **QT** in *.pro file add line: `ANDROID_EXTRA_LIBS *= (NDK_ROOT)/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a/libc++_shared.so  /*example for armeabi-v7a*/` 