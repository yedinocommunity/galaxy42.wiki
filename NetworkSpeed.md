# Goal/TODO

Measure network speed on each step of data processing, using various tools and tiny example programs,
to know what speed is possible to achieve and what for G42 should aim.

Run test on Linux/PC, Mac/Intel, Windows/PC, Linux/ARM (rpi), Linux+Android/Phone-ARM,Linux/MIPS ,...

Analyze older research: [trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)

# general speeds

## Lo-Lo

What is data transfer from localhost to localhost?

|Mbit/s | MB/s| proto | packet|device |program  |task   |config           |computer           |notes|                      
|-------|-----|-------|-------|-------|---------|-------|-----------------|-------------------|-----|
|44000  |5500 |TCP    | ?     | lo    |iperf    |iperf  | default         |[[CompWolf]]-v1    |     |
|27900  |3400 |TCP    | ?     | lo    |iperf    |iperf  | default         |[[CompDragon]]-v1  |     |
|       |     |       |       |       |         |       |                 |                   |     |


TCP using iperf
* * 44000 Mbit/s (5500 MB/s) at some good conditions
tested with program iperf (iperf -s // first to run server, iperf -c localhost // on other termonal to run client) on [[CompWolf]]-v1 OS debian9 by @..... {{ref1}}
* * 27900 MBit/s (3400 MB/s) as above, on [[CompDragon]]-v1

* 65000 B UDP packets using python script: ....

# reading on wire

## UDP from localhost

In network model (best so far) we have speed for reading Wire UDP from localhost:

* Wire: RECV={82.261 MB/s 0.080333 Mp/s};
On d29a0ae2b1df47f03e8424304925c52d8fe39c06 with ./a.out 192.168.1.107 2345 crypto=0 wire_buf=4 wire_sock=2 wire_ios=2 wire_ios_thr=2 tuntap_weld=2 tuntap_sock=1 tuntap_ios=-1 tuntap_ios_thr=2 tuntap_weld_sleep=1 tuntap_block mt_strand mport

* ... up to ~110 MB/s with **3 clients sending** on 3 ports, and listening on 3 ports, ./a.out 192.168.1.107 2345 crypto=0 wire_buf=8 wire_sock=3 wire_ios=3 wire_ios_thr=4 tuntap_weld=2 tuntap_sock=1 tuntap_ios=-1 tuntap_ios_thr=2 tuntap_weld_sleep=1 tuntap_block mt_strand mport

# Links to other tests:
[trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)


# Research notes

{{ref1}}




