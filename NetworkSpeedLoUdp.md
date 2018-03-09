# 🚚 Old article

This is old - for updates see [[PerformanceLab]] instead.

This tests - part of [[NetworkSpeed]] - aim to find optimal speed of: **localhost UDP transfer** on given platforms.

# Tests: lo-lo C-socket vs Netmodel (as now/instead blocking/with O3)

* recv and send programs are `nice -n -18`
* recv is **src-tools/netutils/asio_receive_block** e.g. 6cc00d356df1dd1e2dd9338001b64022aae308f4 and 0661457227666dcbb08dbc4939d821b5796c6e04
* send is **src-tools/netutils/asio_send_block** (same commit)
* data is **1500 B UDP**
* **lo use** is load of  loopback card - **glance** program (but ignored for some tests, not important)

**Notation:**
* 1 object = 1 thread
* 🎲🎲🎲 = 3 threads, not pinned
* 📌📌📌 = 3 threads, each **pinned to some core** that was free
* 📟4 = thread on given core, core number #4

ores, each is pinned to some given CPU ; 🎲×4 = 4 times running a thread, that is NOT pinned down so kernel schedules it as it wants possibly moving between cores.

Braces {...} marks groups (by port), {c1}{c2,c3} {c5}{c6} means that first {group} is core1 sending to core5, and second {group} is core2 and core3 sending both into core6.

## 1500 UDP

Summary across platforms

|    |Comp                    |Platform      |**Recv Mb/s**|Notes|
|----|------------------------|--------------|-------------|-----|
|    |[Dragon](CompDragon)   |Linux 86_64   |6,800        |     |
|    |[[WDeb9|CompWDeb9]]     |Linux 86_64   |11,000       |     |


On [[Dragon|CompDragon]]-v1 - total 6 HW threads

|    |Cnt Idle|Cnt Recv |Cnt Send    |**Recv Mb/s**|...netmodel|Notes|
|----|--------|---------|------------|-------------|-----------|-----|
|    |0       |1 📌       |5 📌📌📌📌📌        |5,900         |?       |Any layout|
|    |📟5  |📟0   |4 📌📌📌📌          |6,200        |?       ||
| +  |📟4  |📟5   |4 📌📌📌📌         |6,500        |?       ||
|    |...  |?   |×4       |...           |?           |Other layouts with idle=2? 🏗️ @Mikurys?|
|    |📟4 📟3|📟5   |3 📌📌📌          |5,000        |?       ||
|    |📟4 📟3 📟2|📟5   |2 📌📌          |3,700        |?       ||
|    |📟4 📟3 📟2 📟1|📟5  |1 📌              |2,300        |2,700-2,900       ||
| 🥇 |0           |{📟0}<br/> {📟1}<br/> | {📟2,📟3}<br/> {📟4,📟5}<br/>  |6,800 (2×3400)|?       |2 pairs: c2,c3->c0 and c4,c5->c1|
|    |📌📌         |{📟0}<br/> {📟1}<br/> | {📟3} {📟5}  |4,200 (2×2100)|?       |2 pairs|
|    |0           |{📟0}<br/> {📟1}<br/> {📟2}<br/> | {📟3}<br/> {📟4}<br/> {📟5}<br/>  |5,000 sum|?       |3 pairs 1-to-1; Speed 1700+2600+700|
|    |📌📌         |{📟0}<br/> {📟1}<br/> | {📟3}<br/> {📟4}<br/>  |5,600 (2000+3600)|?       |2 pairs 1-to-1|
|    |0       |1×🎲 | 5×🎲🎲🎲🎲🎲   |5,700|?       ||
|    |1×🎲    |1×🎲 | 4×🎲🎲🎲🎲   |6,300|?       ||


On [[WDeb9|CompWDeb9]]-v1 - total 4 HW threads - VM

|    |Cnt Idle|Cnt Recv |Cnt Send    |**Recv Mb/s**|...netmodel|Notes|
|----|--------|---------|------------|-------------|-----------|-----|
| 🥇  |0      |📟0      |3 📌📌📌    |11,000       |4,800 🛑  ||
|     |0      |{📟0📟1} | 📌📌   | N/A            | 5,100  |TODO: match in async code|
|     |0      |{📟0📟1} | 📌📌   | N/A            | 5,700  |with increased: wire_buf=512|
|     |0      | ?      | ?   |             | ?  |TODO: match in async code|
|    |📟1      |📟0      |2 📌📌      |9,500        |?      |glances lo = 9,700|
|    |📟2      |📟0      |2 📌📌      |9,500        |?      | |
|    |📟0      |📟1      |2 📌📌      |9,500        |?      | |
|    |📌📌     |📌       |📌          |5,200        |5,500|glances lo = 5,200 |
|    |📌📌     |{📌📌}   |📌          |N/A          |5,000|Two threads receive on same socket|
|    |0      |{📟0}{📟1} |{📟2}{📟3}    |7,400 sum    |?      |Two pairs|


On [[Wolf|CompWolf]]-v1

|    |Cnt Idle|Cnt Recv |Cnt Send    |**Recv Mb/s**|...netmodel|Notes|
|----|--------|---------|------------|-------------|-----------|-----|
| 🥇  |0      |📟0      |3 📌📌📌    |6,553       |6,560    |same on all layouts|
|    |📟1      |📟0      |2 📌📌      |5,479        |6,292      | |
|    |📟2      |📟0      |2 📌📌      |4,767        |4,966      | |
|    |📟0      |📟1      |2 📌📌      |5,549        |6139      | |
|    |📌📌     |📌       |📌          |3,440        |3,641      | |
|    |0      |{📟0}{📟1} |{📟2}{📟3}    |3,867 sum    |3,526      |Two pairs|
|    |0      |{📟0}{📟2} |{📟1}{📟3}    |4,691 sum    |4,621      |Two pairs|


## 100 UDP
Summary across platforms

|    |Comp                    |Platform      |**Recv Mb/s**|Notes|
|----|------------------------|--------------|-------------|-----|
| 🥇 |[[Dragon|CompDragon]]   |Linux 86_64   | 490         |     |


On [[Dragon|CompDragon]]-v1 - total 6 HW threads

|    |Cnt Idle|Cnt Recv |Cnt Send    |**Recv Mb/s**|Notes|
|----|--------|---------|------------|-------------|-----|
|    |0       |1 📌     |5 📌📌📌📌📌 | 430         |    |
| 🥇 |0       |{📟0}<br/> {📟1}<br/> | {📟2,📟3}<br/> {📟4,📟5}<br/>  |490 (2×245)|?       |2 pairs: c2,c3->c0 and c4,c5->c1|



## 65000 UDP
Summary across platforms

|    |Comp                    |Platform      |**Recv Mb/s**|Notes|
|----|------------------------|--------------|-------------|-----|
| 🥇 |[[Dragon|CompDragon]]   |Linux 86_64   | 50,000      |     |


On [[Dragon|CompDragon]]-v1 - total 6 HW threads

|    |Cnt Idle|Cnt Recv |Cnt Send    |**Recv Mb/s**|Notes|
|----|--------|---------|------------|-------------|-----|
|    |0       |1 📌     |5 📌📌📌📌📌 |39,600        |    |
| 🥇 |0       |{📟0}<br/> {📟1}<br/> | {📟2,📟3}<br/> {📟4,📟5}<br/>  |50,000 (2×25,000)|?       |2 pairs: c2,c3->c0 and c4,c5->c1|











# Tests: lo-lo iperf vs our C-socket and python code, by Mikurys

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


