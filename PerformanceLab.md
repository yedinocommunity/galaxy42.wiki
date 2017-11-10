Here are methods to run some (half-)automated tests for performance.

## Sender -> Wire

* automated
* * on remote machine you setup UDP sender in remote mode, e.g. `sudo nice -n -18 ./asio_send_block remote 192.168.1.100 9011  0.0.0.0  $((60*24*10)) SOME_PASSWORD_HERE`
* * on the test machine that will receive data, run python `scriptasio_send_N_receive_1_block.py`
* * data file is created there; draw with GNUplot ; Example scripts could be around https://github.com/yedinocommunity/pictures/tree/master/data/crypto_bench/all_crypto_mt_max/Harry_v1
* manual (deprecated)
* * you run local netmodel (./tunserver)
* * you run on remote sender machine command to spam e.g. UDP


