# Compilation
(Example for android-armv7-a)
* Download **libsodium** `git clone https://github.com/jedisct1/libsodium.git`
* Run **autogen** `./autogen.sh`
* Set ANDROID_NDK_HOME `export ANDROID_NDK_HOME=(NDK_ROOT)`
* Now you must run `./dist-build/android-armv7-a.sh` (I use armv7. You can use other version. You find available version in _dist-build folder_)
# Problem with compilation (Propably you dont have set compilator in android-armv7-a.sh)
(Example for android-armv7-a)
* Open **dist-build/android-armv7-a.sh** in editor e.g `vim dist-build/android-armv7-a.sh`
* Add compiler compatible with the version (You find this in (NDK_ROOT/toolchains)) e.g `CC="arm-linux-androideabi-gcc"`
* Edit file **HOST_COMPILER** e.g `HOST_COMPILER=arm-linux-androideabi` as above
* Now you can run `./dist-build/android-armv7-a.sh`