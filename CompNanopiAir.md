(moved from https://github.com/yedinocommunity/galaxy42/wiki/comp%3A-nanopi-air/_edit)

nanopi air:
http://wiki.friendlyarm.com/wiki/index.php/NanoPi_NEO_Air

arm A7 development board quad-core +512 MB ram with WiFi

os : armbian (debian for arms) 
kernel 4.13.12

tunserver was build via cross compilation with gcc/g++ 6.4

installed by:
 aptitude install gcc-6-arm-linux-gnueabihf g++-6-arm-linux-gnueabihf

to cross compile you need libraries from device(i've using it from sd card - but beter idea is copy /lib/arm-linux-gnueabihf/ ,/usr/lib/arm-linux-gnueabihf/ and /usr/include to /opt/cross-arm and set path to /opt/corss-arm) 


version of libreries was gcc-6.3 and it worked (since gcc have forward binary compatibylyty of libraries)

to make proper linking i've created symbolic links in /libs/arm-linux-gnueabi-hf/- but is should be resolved via set PATH="path to specyfic directories for this toolchain "

cmake command : 
cmake -DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++-6 -DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-gcc-6 -DBOOST_ROOT="path to boost for arm" -DBOOST_LIBRARYDIR="path to boost for arm"-DSODIUM_ROOT_DIR="path to boost for arm" .


setting up wifi was wia nmcli dev wifi ssid "nazwasieci" password haslo