# Goal/TODO

Measure network speed on each step of data processing, using various tools and tiny example programs,
to know what speed is possible to achieve and what for G42 should aim.

Run test on Linux/PC, Mac/Intel, Windows/PC, Linux/ARM (rpi), Linux+Android/Phone-ARM, Linux/MIPS.

See research: [trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)

# Conclusion

Speed of End2End transfer should be ..... Mb/s for optimal, and .... Mb/s for normal (UDP-1500, TCP-1MB) data.  
Speed for routing of packets in network should be ..... Mb/s for jumbo, and ..... Mb/s for normal wires.

This is currently **NOT yet** implemented.

## Conclusion details

Max speed of sending local UDP data, from TUN to Wire, encrypt+auth, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-65K, ..... Mb/s UDP-1500, ..... Mb/s UDP-100, ..... Mb/s TCP-10K, ..... Mb/s TCP-1MB

Max speed of receiving UDP data, from Wire, verify+verify+decrypt, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-65K, ..... Mb/s UDP-1500, ..... Mb/s UDP-100, ..... Mb/s TCP-10K, ..... Mb/s TCP-1MB

Max speed of routing data, from Wire to another Wire, with verify+auth in middle, on 6-core Intel (like [[Dragon|CompDragon]]),
is: ..... Mb/s UDP-9K, MB/s UDP-1500 (**other speeds?** for node2node then for weld operations?).

Detailed steps and their speed on computer like [[Dragon|CompDragon]]

|step                 |UDP-65K     |UDP-1500    |UDP-100     |TCP-10K|TCP-1MB|
|---------------------|------------|------------|------------|-------|-------|
|lo send (iperf)    |230,000     |808         |67          |       |       |
|lo send + use bytes|     |         |          |       |       |
|lo send + [[cryptoEA|GlossaryShortCrypto]]|     |         |          |       |       |
|TUN send + use bytes|     |         |          |       |       |
|TUN send + cryptoEA|     |         |          |       |       |
|TUN send + cryptoEAA|     |         |          |       |       |
|TUN send + cryptoEAA + wire lo|     |         |          |       |       |
|TUN send + cryptoEAA + wire 1Gbit NIC|     |         |          |       |       |
|TUN send + cryptoEAA + wire 10Gbit NIC|     |         |          |       |       |
|lo wire recv|     |         |          |       |       |
|lo wire recv + cryptoV|     |         |          |       |       |
|lo wire recv + cryptoVA + wire lo |     |         |          |       |       |
|lo wire recv + cryptoVA + wire 1Gbit NIC |     |         |          |       |       |
|lo wire recv + cryptoVA + wire 10Gbit NIC |     |         |          |       |       |
|lo wire recv + cryptoVVD|     |         |          |       |       |
|lo wire recv + cryptoVVD + write TUN|     |         |          |       |       |
|1Gbit NIC wire recv + cryptoVVD + write TUN|     |         |          |       |       |
|10Gbit NIC wire recv + cryptoVVD + write TUN|     |         |          |       |       |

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

### Tests: lo-lo C-socket vs Netmodel (as now/instead blocking/with O3)

* All on [[CompDragon]]-v1
* **lo use** means load of loopback card as read e.g. from glances program

```
asio_send_N_receive_1_block.py

int CORE_NUM=8

loop RECV_NUM {
CORE_RECV={4}
CORE_SEND={0,1,2,3, - ,5,6,7}

foreach CORE_SEND taskset -c **2** ./asio_send_block 127.0.0.1 9000  999999  foo 1500 -1 

taskset -c **4** ./asio_receive_block 9000
take last line

kill all process

}

```


|    |Send program|Recv program      |**Recv Mb/s**|lo use Mb/s|Notes|
|----|------------|------------------|-------------|-----------|-----|
|    |run ×1      |asio_receive_block|


### Tests: lo-lo iperf vs our C-socket and python code, by Mikurys

This tests conclusion: our C-socket micro program is as fast as iperf for lo-lo; Python is around -40% slower then C speed. Iperf was slower for small packets, as it does more work (some kind of ACK/sequence). Our C/Python program loaded 1 full core as it has no bw limiting/congestion.

(Table shows it a bit slower, but for iperf data we written max transfer from few 30sec test, and for C it was long time run and avg. from it).


|Mbit/s  |prot|packet|device|task  |config           |computer           |notes|                      
|--------|----|------|------|------|-----------------|-------------------|-----|
|54,000 |UDP |65000 |lo    |iperf |-u -b 55G -l 65000 -t 30|[[Wolf|CompWolf]]-v1||
|1,100|UDP |1500 |lo    |iperf   |-u -b 1.1G  -l 1500 -t 30|[[Wolf|CompWolf]]-v1||
|70|UDP |100 |lo    |iperf       |-u -b 70M  -l 100 -t 30|[[Wolf|CompWolf]]-v1||
|31,244 |UDP |65000 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]] |--size 65000|[[Wolf|CompWolf]]-v1||
|2,310|UDP |1500 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]]   |--size 1500|[[Wolf|CompWolf]]-v1||
|147|UDP |100 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]]       |--size 100|[[Wolf|CompWolf]]-v1||
|53,606 |UDP |65000 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]] |127.0.0.1 9000 ipv4 65000|[[Wolf|CompWolf]]-v1||
|4,346|UDP |1500 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]]   |127.0.0.1 9000 ipv4 1500|[[Wolf|CompWolf]]-v1||
|297|UDP |100 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]]       |127.0.0.1 9000 ipv4 100|[[Wolf|CompWolf]]-v1||
|60,759 |UDP |65000 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/bcc9b025afe8af5303193e0e381d6e7ea6f77fb2/asio_udp_cli]] |127.0.0.1 9000 1000000 sdf 65000 -1|[[Wolf|CompWolf]]-v1|client and server run with nice -n -18 taskset -c|
|3,253|UDP |1500 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/bcc9b025afe8af5303193e0e381d6e7ea6f77fb2/asio_udp_cli]]   |127.0.0.1 9000 1000000 sdf 1500 -1|[[Wolf|CompWolf]]-v1|client and server run with nice -n -18 taskset -c|
|225|UDP |100 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/bcc9b025afe8af5303193e0e381d6e7ea6f77fb2/asio_udp_cli]]       |127.0.0.1 9000 1000000 sdf 100 -1|[[Wolf|CompWolf]]-v1|client and server run with nice -n -18 taskset -c|
|1,483 |UDP |65000 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]] |--size 65000|[[TXpi|CompTXpi]]-v1||
|332|UDP |1500 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]]   |--size 1500|[[TXpi|CompTXpi]]-v1||
|24|UDP |100 |lo    |[[python script|https://github.com/mikurys/udp_lo_test/tree/ec15068f6183f8a143525d0647c5342025045674]]       |--size 100|[[TXpi|CompTXpi]]-v1||
|3,674 |UDP |65000 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]] |127.0.0.1 9000 ipv4 65000|[[TXpi|CompTXpi]]-v1||
|588|UDP |1500 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]]   |127.0.0.1 9000 ipv4 1500|[[TXpi|CompTXpi]]-v1||
|39|UDP |100 |lo    |[[c code|https://github.com/rfree-d/antinet/tree/7082c4f2ba8aa19cff46bdecfac0b23026b93f95/doc_and_drafts/net_trivial_tests]]       |127.0.0.1 9000 ipv4 100|[[TXpi|CompTXpi]]-v1||
|3,854 |UDP |65000 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/1a2b4e6d85e70dfb3e163f7f764a961f2a8ac2a2/asio_udp_cli]] |127.0.0.1 9000 1000000 sdf 65000 -1|[[TXpi|CompTXpi]]-v1|client and server run with nice -n -18 taskset -c|
|567|UDP |1500 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/1a2b4e6d85e70dfb3e163f7f764a961f2a8ac2a2/asio_udp_cli]]   |127.0.0.1 9000 1000000 sdf 1500 -1|[[TXpi|CompTXpi]]-v1|client and server run with nice -n -18 taskset -c|
|38|UDP |100 |lo    |[[boost asio|https://github.com/mikurys/cppfuns/tree/1a2b4e6d85e70dfb3e163f7f764a961f2a8ac2a2/asio_udp_cli]]       |127.0.0.1 9000 1000000 sdf 100 -1|[[TXpi|CompTXpi]]-v1|client and server run with nice -n -18 taskset -c|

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
|500        |107   |206 215 |
|1000       |196   |196 698 |
|2000       |280   |279 637 |
|5000       |452   |364 773 |
|10000      |634   |449 902 |
|65000      |741   |520 098 |
### Sending udp packets from 2 threads, tun read 2 thread asynchronous (ioservice.run() called 2 times)
|Packet size|MB/s  |Pakets/s|
|-----------|------|--------|
|500        |86    |165 648 |
|1000       |166   |166 535 |
|2000       |215   |214 620 |
|5000       |373   |301 172 |
|10000      |459   |325 797 |
|65000      |639   |448 804 |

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