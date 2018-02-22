1. Checking out source

If you want to use trunk, use the below line:

git clone https://www.github.com/openwrt/openwrt

If you want to use a release source, use this:

git clone https://www.github.com/openwrt/openwrt -b v17.01.4
(Verify the release name on Github.)



2. Go to openwrt directory

cd openwrt/



3. Update feeds:

./scripts/feeds update -a



4. Download Galaxy packages from [packages](https://github.com/sdf5/OpenWrt-packages.git)



5. Copy Galaxy packages to feeds

cp path/to/downloaded/packages/* feeds/packages/libs/ -r



6. Update feeds:

./scripts/feeds update -a



7. Make downloaded package/packages available in make menuconfig

./scripts/feeds install -a



8. The OpenWrt build system configuration interface

make menuconfig



9. Set "Target System", "Subtarget", "Target Profile", check Galaxy42 package ans save config



10. download sources

make download



11. Build the image

make


After a successful build, the freshly built image(s) can be found in the newly created ./bin directory.






