# 🚚 Old article

This is old - for updates see [[PerformanceLab]] instead.

# Goal/TODO

Measure network speed on each step of data processing, using various tools and tiny example programs,
to know what speed is possible to achieve and what for G42 should aim.

Run test on Linux/PC, Mac/Intel, Windows/PC, Linux/ARM (rpi), Linux+Android/Phone-ARM, Linux/MIPS.

See old research: [trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)

See: [[NetworkSpeedLoUdp]] | [[NetworkSpeed10Gb]] | [[NetworkSpeedThreads]] | [[NetworkSpeedCrypto]]

# Conclusion

Speed of End2End transfer should be ..... Mb/s for optimal, and .... Mb/s for normal (UDP-1500, TCP-1MB) data.  
Speed for routing of packets in network should be ..... Mb/s for jumbo, and ..... Mb/s for normal wires.

This is currently **NOT yet** implemented.

# Results / Hints

* from testing 10GBit wire input (just input, or with crypto)
* * simple blocking is 1% faster then any async, for this workload. (we can ignore this)
* * use **-O3** (around 5% ?)
* * run as **nice -n 18** for maximum times
* * use **mutex, not strand** (at least for this type of workflow)
* * use wire_buf=64 or more (this increases number of **workflow** in ASIO use)
* * TODO: AsioRAsync is 1% slower @ 9000 blocks
* * TODO: why AsioRAsync is keeps speed when sending via fiber+eth vs just fiber, while NetMode drops speed (is it.. confirm...............) 🏗️🏗️
* * 1500B packets sending is much more slower than 1472B packets sending

## Conclusion details

Max speed of sending local UDP data, from TUN to Wire, encrypt+auth, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-65K, ..... Mb/s UDP-1500, ..... Mb/s UDP-100, ..... Mb/s TCP-10K, ..... Mb/s TCP-1MB

Max speed of receiving UDP data, from Wire, verify+verify+decrypt, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-65K, ..... Mb/s UDP-1500, ..... Mb/s UDP-100, ..... Mb/s TCP-10K, ..... Mb/s TCP-1MB

Max speed of routing data, from Wire to another Wire, with verify+auth in middle, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-9K, MB/s UDP-1500 (**other speeds?** for node2node then for weld operations?).

Detailed steps and their speed on computer like [[Dragon|CompDragon]]

|step                 |UDP-65K     |UDP-1500    |UDP-100     |TCP-10K|TCP-1MB|Notes
|---------------------|------------|------------|------------|-------|-------|---------|
|lo send + ACK? (iperf)    | (230,000)     | (808)         | (67)          |       |       | |
|lo asio_send_block | 39,000 - 50,000 | 5,700 - 6,800   | 430 - 490          |       |       | [[NetworkSpeedLoUdp]] |
|lo send + use bytes|     |         |          |       |       | |
|lo send + [[cryptoEA|GlossaryShortCrypto]]|     |         |          |       |       | |
|TUN send + use bytes|     |         |          |       |       | |
|TUN send + cryptoEA|     |         |          |       |       | |
|TUN send + cryptoEAA|     |         |          |       |       | |
|TUN send + cryptoEAA + wire lo|     |         |          |       |       | |
|TUN send + cryptoEAA + wire 1Gbit NIC|     |         |          |       |       | |
|TUN send + cryptoEAA + wire 10Gbit NIC|     |         |          |       |       | |
|lo wire recv|     |         |          |       |       | |
|lo wire recv + cryptoV|     |         |          |       |       | |
|lo wire recv + cryptoVA + wire lo |     |         |          |       |       | |
|lo wire recv + cryptoVA + wire 1Gbit NIC |     |         |          |       |       | |
|lo wire recv + cryptoVA + wire 10Gbit NIC |     |         |          |       |       | |
|lo wire recv + cryptoVVD|     |         |          |       |       | |
|lo wire recv + cryptoVVD + write TUN|     |         |          |       |       | |
|1Gbit NIC wire recv + cryptoVVD + write TUN|     |         |          |       |       | |
|10Gbit NIC wire recv + cryptoVVD + write TUN|     |         |          |       |       | |

UDP-65K are UDP packets of 65000 Byte, analogous UDP-1500 for 1500 Byte.  
TCO-10K are TCP stream writes with 10,000 Byte duffer, and TCP-1MB writes of 1,000,000 Bytes.

# speed testing

## Lo-Lo

🏗️Help🏗️ wanted: run 📓test📓 on your computer; -or- find 🥈best🥈 speed using any tool (find method that gives +5% better results then current method compared on same hardware).

Current best speeds:

| |TestNr|Category|Mbit/s|who|how|
|-|------|--------|------|---|---|
|🥈|{{ref2}}|UDP send, 65000 B packets, Linux PC|230,000|[[rfree|UserRfree]]|iperf|
|🥈|{{ref3}}|UDP send, 1500 B packets, Linux PC|808|[[rfree|UserRfree]]|iperf|
|🥈|{{ref4}}|UDP send, 100 B packets, Linux PC|67|[[rfree|UserRfree]]|iperf|


Not verified results (add your results here)
* 📓 ...

What is data transfer from localhost to localhost?

|Test    |Mbit/s  |prot|packet|device|task  |CPU|config           |computer           |notes|                      
|--------|--------|----|------|------|------|---|-----------------|-------------------|-----|
|        |44,000  |TCP | ?    |lo    |iperf |mini| default         |[[Wolf|CompWolf]]-v1    |     |
|        |27,900  |TCP | ?    |lo    |iperf |mini| default         |[[Dragon|CompDragon]]-v1  |     |
|        |27,900  |TCP | ?    |lo    |iperf |mini| default         |[[Dragon|CompDragon]]-v1  |     |
|{{ref2}}|230,000 |UDP |65000 |lo    |iperf |FULL|-u -b 9000M -l 65000 -P 32|[[Dragon|CompDragon]]-v1||
|{{ref5}}|270,000; 109,000|UDP |65000 |lo    |iperf  |FULL|-u -b 9000M -l 65000 -P 32|[[WDeb9|CompWDeb9]]-v1|glances say 270GBit; iperf say 109 GBit|
|{{ref3}}|808|UDP |1500 |lo    |iperf   |FULL|-u -b 9000M  -l 1500 -P 16|[[Dragon|CompDragon]]-v1||
|{{ref4}}|67|UDP |100 |lo    |iperf       |FULL|-u -b 9000M  -l 100 -P 4|[[Dragon|CompDragon]]-v1||

Notes for fast iperf (many threads):
* run test few times, restarting also server, sometimes result could be lower, or often it does not show the [SUM] total speed line. And run server with many threads and large buffer.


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

# Reading from TUNTAP
Test parameters:
MTU = 1500
Protocol: UDP
Test program https://github.com/robertoleksy/tun_windows_test
build for linux:
`cmake .`
`make main_linux_tun`
run
`sudo ./main_linux_tun` and in second console
`iperf -V -t 1000 -u -c fc9d:0101:0101:0101:0101:0101:0101:1111 -l 1452 -P 2 -b 9000M`

## Windows (Windows 7, CPU Intel i5-4210H 2.9GHz)
### Sending udp packets from 2 threads, tun read 1 thread synchronous
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |103   |197 376 |
|1000       |200   |200 769 |
|2000       |202   |201 856 |
|5000       |242   |195 277 |
|10000      |286   |203 291 |
|65000      |276   |193 949 |
### Sending udp packets from 2 threads, tun read 1 thread asynchronous (ioservice.run() called 1 time)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |141   |263 686 |
|1000       |255   |252 141 |
|2000       |259   |255 477 |
|5000       |306   |245 720 |
|10000      |328   |231 004 |
|65000      |348   |242 271 |
### Sending udp packets from 2 threads, tun read 2 thread asynchronous (ioservice.run() called 2 times)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |117   |218 692 |
|1000       |219   |217 143 |
|2000       |298   |293 512 |
|5000       |350   |279 499 |
|10000      |435   |306 083 |
|65000      |358   |249 374 |

![windows chart](https://raw.githubusercontent.com/yedinocommunity/pictures/master/tun_speed/windows_tun_chart.png)
## Linux(Mint 18.1, CPU Intel Celeron G1610 2.60GHz)
### Sending udp packets from 2 threads, tun read 1 thread synchronous
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |113   |217 067 |
|1000       |219   |220 082 |
|2000       |330   |329 072 |
|5000       |524   |423 091 |
|10000      |768   |545 000 |
|65000      |962   |675 900 |
### Sending udp packets from 2 threads, tun read 1 thread asynchronous (ioservice.run() called 1 time)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |101   |193 278 |
|1000       |196   |196 698 |
|2000       |244   |243 788 |
|5000       |410   |330 694 |
|10000      |566   |402 077 |
|65000      |589   |413 512 |
### Sending udp packets from 2 threads, tun read 2 thread asynchronous (ioservice.run() called 2 times)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |83    |160 696 |
|1000       |159   |159 434 |
|2000       |227   |226 294 |
|5000       |396   |319 938 |
|10000      |533   |378 741 |
|65000      |663   |465 953 |

![rain chart](https://raw.githubusercontent.com/yedinocommunity/pictures/master/tun_speed/rain_tun_chart.png)
## Linux(Wolf)
### Sending udp packets from 2 threads, tun read 1 thread synchronous
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |183   |351 427 |
|1000       |346   |347 071 |
|2000       |565   |563 300 |
|5000       |1134  |915 073 |
|10000      |1760  |1 249 481 |
|65000      |1978  |1 389 510 |
### Sending udp packets from 2 threads, tun read 1 thread asynchronous (ioservice.run() called 1 time)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |194   |372 188 |
|1000       |371   |371 778 |
|2000       |625   |623 786 |
|5000       |913   |704 878 |
|10000      |1116  |789 259 |
|65000      |1123  |788 730 |
### Sending udp packets from 2 threads, tun read 2 thread asynchronous (ioservice.run() called 2 times)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |161   |308 901 |
|1000       |310   |310 655 |
|2000       |384   |351 187 |
|5000       |512   |384 354 |
|10000      |541   |381 615 |
|65000      |542   |318 039 |

![wolf chart](https://raw.githubusercontent.com/yedinocommunity/pictures/master/tun_speed/wolf_tun_chart.png)
# Links to other tests:
[trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)


# Research notes

### {{ref1}}
...

### {{ref2}}

```
(console2)
/usr/bin/time iperf -u -s -l 65000 -P 256

(console1)
/usr/bin/time iperf -t 10  -u -c localhost -b 9000M -l 65000 -P 32
------------------------------------------------------------
Client connecting to localhost, UDP port 5001
Sending 65000 byte datagrams
UDP buffer size:  208 KByte (default)
------------------------------------------------------------
[344] local 127.0.0.1 port 42376 connected with 127.0.0.1 port 5001
[314] local 127.0.0.1 port 53436 connected with 127.0.0.1 port 5001
...
[342]  0.0-10.0 sec  8.12 GBytes  6.98 Gbits/sec
[342] Sent 134838 datagrams
🚩[SUM]🚩  0.0-10.0 sec   268 GBytes   🚩230🚩 Gbits/sec
[316] WARNING: did not receive ack of last datagram after 10 tries.
[255] WARNING: did not receive ack of last datagram after 10 tries.
...
[344] WARNING: did not receive ack of last datagram after 10 tries.
2.02user 51.35system 0:12.54elapsed 425%CPU (0avgtext+0avgdata 6148maxresident)k
0inputs+0outputs (0major+1168minor)pagefaults 0swaps
```

### {{ref3}}

WARNING: read speed from "glances" or other "top", because iperf client never finishes and never shows SUM summary in this test (was better in {{ref2}} for some reason).

```
(console2)
iperf -u -s -l 65000 -P 32 

(console1)
/usr/bin/time iperf -t 8  -u -c localhost -b 9000M  -l 1500 -P 16
...
[917] local 127.0.0.1 port 46559 connected with 127.0.0.1 port 5001
[904] local 127.0.0.1 port 51505 connected with 127.0.0.1 port 5001
^C[ ID] Interval       Transfer     Bandwidth
[911]  0.0- 7.4 sec  46.4 MBytes  52.5 Mbits/sec 🚫warning this reading is wrong, just 1 thread🚫
[911] Sent 32673 datagrams
...

read results from "glances".
```


### {{ref4}}

```
iperf -u -s -l 65000 -P 32 
iperf -t 8  -u -c localhost -b 9000M  -l 100 -P 4
```

## {{ref5}}

Glances shows lo 207 Gbit:
```
lo         🚩269Gb🚩  269Gb 
```

while iperf says around 109 Gbit or sometimes totally other number (in other tests like ref3, ref4 etc iperf was not showing the SUM line. perhaps a bug in Debian8?)  
iperf server said:
```
[SUM]  0.0-30.1 sec   439 GBytes   🚫125 Gbits/sec🚫   0.922 ms 3373860/10619957 (32%)
[SUM] 0.00-30.06 sec  88 datagrams received out-of-order
```
iperf client for same test said:
```
[SUM]  0.0-30.1 sec  53.3 GBytes  🚫15.2 Gbits/sec🚫
[SUM] Sent 879727 datagrams
```