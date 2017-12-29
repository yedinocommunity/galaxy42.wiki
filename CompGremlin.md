Gremlin is RaspberryPi 3b computer with raspbian (debian for raspbbery ) downloaded from
https://www.raspberrypi.org/downloads/raspbian/
and colned via dd on sd card
on windows you can use


running ssh is described here
https://www.raspberrypi.org/documentation/remote-access/ssh/

    Enter sudo raspi-config in a terminal window
    Select Interfacing Options
    Navigate to and select SSH
    Choose Yes
    Select Ok
    Choose Finish

install packages : 
aptitude install
libboost-program_options1.62
libboost_chrono1.62
libboost_atomic1.62
libboost_system1.62


copy tunserver.elf(via ssh) -build for nanopi(search in wiki how to) and run on your raspberrypi

#gitian compability

bitcon 0.15.1 from 
 https://bitcoincore.org/bin/bitcoin-core-0.15.1/bitcoin-0.15.1-aarch64-linux-gnu.tar.gz
https://bitcoincore.org/bin/bitcoin-core-0.15.1/bitcoin-0.15.1-arm-linux-gnueabihf.tar.gz 
was downloaded
version arm-linux-gnueabi is worked, aarch64- not.




