# Goal/TODO

Measure network speed on each step of data processing, using various tools and tiny example programs,
to know what speed is possible to achieve and what for G42 should aim.

Run test on Linux/PC, Mac/Intel, Windows/PC, Linux/ARM (rpi), Linux+Android/Phone-ARM,Linux/MIPS ,...

Analyze older research: [trivial tests](https://github.com/rfree-d/antinet/tree/zzz_fastnet_dev/doc_and_drafts/net_trivial_tests/ipbench)

# general speeds

## Lo-Lo

🏗️Help🏗️ wanted: run 📓test📓 on your computer; -or- find 🥈best🥈 speed using any tool (find method that gives +5% better results then current method compared on same hardware).

Current best speeds:

| |Category|Best speed Mbit/s| MB/s|who|how|
|-|--------|-----------------|-----|---|---|
|🥈|UDP send, in 65000 B packets, on Linux PC|230,000 |28,750|[[UserRfree]]|iperf, see {{ref2}}|
|🥈|UDP send, in 1500 B packets| 808 | 100 |[[UserRfree]]|iperf, see {{ref3}}|
|🥈|UDP send, in 100 B packets| 67 | 8 |[[UserRfree]]|iperf, see {{ref4}} |

Not verified results (add your results here)
* 📓 ...

What is data transfer from localhost to localhost?

|Mbit/s  | MB/s |prot|packet|device|program/task|CPU|config           |computer           |notes|                      
|--------|------|----|------|------|------------|---|-----------------|-------------------|-----|
|44,000  |5,500 |TCP | ?    |lo    |iperf       |mini| default         |[[CompWolf]]-v1    |     |
|27,900  |3,400 |TCP | ?    |lo    |iperf       |mini| default         |[[CompDragon]]-v1  |     |
|27,900  |3,400 |TCP | ?    |lo    |iperf       |mini| default         |[[CompDragon]]-v1  |     |
|230,000 |28,750|UDP |65000 |lo    |iperf       |FULL|-u -b 9000M -l 65000 -P 32|[[CompDragon]]-v1|{{ref2}}; below; CPU is limit|
|270,000/109,000|33,750/13,625|UDP |65000 |lo    |iperf       |FULL|-u -b 9000M -l 65000 -P 32|[[CompWDeb9]]-v1|glances say 270GBit, iperf say 109 GBit{{ref5}}|
|808 |100|UDP |1500 |lo    |iperf       |FULL|-u -b 9000M  -l 1500 -P 16|[[CompDragon]]-v1|{{ref3}}; below; unknown limit, context-switch?|
|67 |8|UDP |100 |lo    |iperf       |FULL|-u -b 9000M  -l 100 -P 4|[[CompDragon]]-v1|{{ref4}}; below; unknown limit, context-switch?|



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