Here are methods to run some (half-)automated tests for performance.

# 🚚 Main article 

This is the main article (as of 2018-03) superseding e.g. [[NetworkSpeed]] - and  [[NetworkSpeedLoUdp]] | [[NetworkSpeed10Gb]] | [[NetworkSpeedThreads]] | [[NetworkSpeedCrypto]] - etc.
(though still this older articles might contain more details, we'll consolidate knowledge from them here).

## Sender -> Wire

"How fast we can at all read data from Wire UDP at given MTU".

* automated - from `./menu ball`
* * on remote machine you setup UDP sender in remote mode, e.g. `sudo nice -n -18 ./asio_send_block remote 192.168.1.100 9011  0.0.0.0  $((60*24*10)) SOME_PASSWORD_HERE`
* * on the test machine that will receive data, run python `test_speed_packet_size.py`
* * data file is created there; draw with GNUplot ; Example scripts could be around https://github.com/yedinocommunity/pictures/tree/master/data/crypto_bench/all_crypto_mt_max/Harry_v1

* manual (deprecated)
* * you run local netmodel (./tunserver)
* * you run on remote sender machine command to spam e.g. UDP

### Result

#### Effects

[[effect-multi-process-send-blocking]]: When sending through 10 Gbps card like [[NX3031|TestDevicesNX3031_HP]], UDP 8972 (MTU 9000), from 1-thread program ([[asio_send_block]] git=b39804e) then to get max performance, you need to run more then 1 instance of the program. E.g. speeds for increasing number of processes: 

[[effect-multi-module-slowdown]]: When sending through 10 Gbps card like [[NX3031|TestDevicesNX3031_HP]], UDP 8972 (MTU 9000), then if we send through 2 modules instead of 1 module, then the total summarized speed across modules does not increase much.


#### Testing now

Still testing: 🏗️

[[CompBlitz]]-v1 to [[CompDragon]]-v2 (gitrev b39804e75e) so far disappointing 6500 Mbps @8972 in [[Dragon_20171024_122030_rfree|testnr]] , but also same on [[CompHarry]]-v2 to [[CompDragon]]-v2 ; so maybe that is explained by no CPU-pinning and other setup, we had also **~6500 Mbps previously** in [[Harry_20171027_161700|testnr]].


