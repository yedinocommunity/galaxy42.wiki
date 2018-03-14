When sending UDP (or TCP) data in any way through 10 Gbps NIC card like [[TestDevicesNX3031_HP]], UDP 8972 (MTU 9000), then if we send through 2 modules instead of 1 module, then the total summarized speed across modules does not increase much.

As if some limiting factor applies to both modules on card.

# Tests on Blitz 4 modules

## Attempts to improve

### IRQ affinity of driver

Previous tests used for example (also used other setting with 4 cores AFAIR, maybe before irqbalance)

```
for i in $(seq 59 75) ; do cat /proc/irq/$i/smp_affinity ; done
0000,00000000,10000000
0000,00000000,00000020
0000,00000000,00000008
0000,00000000,04000000
0000,00000000,01000000
0000,00000000,04000000
0000,00000000,00000020
0000,00000000,00000008
cat: /proc/irq/67/smp_affinity: No such file or directory
0000,00000000,00000010
0000,00000000,01000000
0000,00000000,00000002
0000,00000000,20000000
0000,00000000,00000020
0000,00000000,00000008
0000,00000000,04000000
0000,00000000,10000000
```

... no change so far...  TODO?


## Tests on both cards in fast PCIe, TCP

Same as below, but **TCP protocol** from `iperf`.

* Server (Dragon, Harry) - `iperf -s -p 5050` (or other ports).
* Client (Blitz) - `iperf -c 192.168.113.200 -p 5001 -l 65000 -t 30` (or other ports, IPs).

|Sender -> Receiver                               | Speed |
|-------------------------------------------------|-------|
|**TCP** iperf x1 -> iperf x1 CompHarry   | 1 × 8.8 Gbps
|**TCP** iperf x2 -> iperf x2 (ports/mods) CompHarry   | 2 × 5.0 Gbps
|**TCP** iperf x2 -> iperf Harry, iperf Dragon   | 2 × 6.6 Gbps
|**TCP** iperf x2 -> iperf Harry, iperf Dragon   | 2 × 8.8 Gbps **when** -P 8 to iperf (after some changes? sysctl, ethtool -k tx- rx, and txqueuelen, irq affinity is ALL ffff ...  OR just -P option to iperf!?)


## Tests on both cards in fast PCIe, UDP

Same as below, just changed cards:

* modA is card **ens9f0** [[NX3031-2|TestDevicesNX3031_HP]](in PCIe **slot 4**) on [[CompBlitz]] with ip 192.168.113.200 that goes into [[CompHarry]] ip .32 [[NX3031-1|TestDevicesNX3031_HP]]
* modB is card **ens9f1** [[NX3031-2|TestDevicesNX3031_HP]](in PCIe **slot 4**) on [[CompBlitz]] with ip 192.168.114.200 that goes into [[CompHarry]] ip .32 [[NX3031-1|TestDevicesNX3031_HP]]
* modC is card ens11f0 [[NX3031-3|TestDevicesNX3031_HP]](in PCIe slot 6) on [[CompBlitz]] with ip 192.168.120.200 that goes into [[CompDragon]] ip .16 [[NX3031-4|TestDevicesNX3031_HP]]
* modD is card ens11f1 [[NX3031-3|TestDevicesNX3031_HP]](in PCIe slot 6) on [[CompBlitz]] with ip 192.168.121.200 that goes into [[CompDragon]] ip .16 [[NX3031-4|TestDevicesNX3031_HP]]

|Sending processes to given card| modA  | modB  | modC  | modD  |notes|
|-------------------------------|-------|-------|-------|-------|-----|
|x6 x0 x0 x0                    | 6.6   |       |       |       |     |
|x6 x6 x0 x0                    | 3.3   | 3.3   |       |       | Second module of given part: -50% speed |
|x0 x0 x6 x6                    |       |       |  3.3  | 3.3   |     |
|x6 x0 x6 x0                    | 5.3   |       |  5.3  |       | Second card, just 1 module per card: -20% speed **but** it can be mitigated, e.g. goes away with TCP on multithreaded iperf -P mostly|
|x6 x6 x6 x6                    | 2.85  | 2.85  |  2.85 |  2.85 |     |
|x12 x12 x12 x12                | 2.97  | 2.97  |  2.97 |  2.97 |     |
|x20 x20 x20 x20                | 3.05  | 3.05  |  3.05 |  3.05 |     |
|x0 x0 x0 x0                    |       |       |       |       |     |



```
6: ens11f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.120.200/32 scope global ens11f0
--
7: ens11f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.121.200/32 scope global ens11f1
--
8: ens9f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.113.200/32 scope global ens9f0
--
9: ens9f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.114.200/32 scope global ens9f1
```

## Test from slower PCIe, UDP

Deprecated (was using 1 card in wrong, slower PCIe).

Tested (on 2018-03-13) sending from [[CompBlitz]] to [[CompDragon]] on 192.168.200.16 and .201.16 , and to [[CompHarry] on 192.168.113.32 and .114.32,
sending via multiple processes of [[asio_send_block]] as of git=d7cd9 ; testing speed in glances (usually same on sender and receiver, noted if otherwise).

No optimizations on sender. Irqbalance seems to have no effect. No other IRQ setup.

* modA is card ens7f0 [[NX3031-2|TestDevicesNX3031_HP]](in [[PCIe slot 2|CompBlitz#slots-expansions]]!) on [[CompBlitz]] with ip 192.168.113.200 that goes into [[CompHarry]] ip .32 [[NX3031-1|TestDevicesNX3031_HP]]
* modB is card ens7f1 [[NX3031-2|TestDevicesNX3031_HP]](in PCIe slot 2!) on [[CompBlitz]] with ip 192.168.114.200 that goes into [[CompHarry]] ip .32 [[NX3031-1|TestDevicesNX3031_HP]]
* modC is card ens11f0 [[NX3031-3|TestDevicesNX3031_HP]](in PCIe slot 6) on [[CompBlitz]] with ip 192.168.120.200 that goes into [[CompDragon]] ip .16 [[NX3031-4|TestDevicesNX3031_HP]]
* modD is card ens11f1 [[NX3031-3|TestDevicesNX3031_HP]](in PCIe slot 6) on [[CompBlitz]] with ip 192.168.121.200 that goes into [[CompDragon]] ip .16 [[NX3031-4|TestDevicesNX3031_HP]]

|Sending processes to given card| modA  | modB  | modC  | modD  |notes|
|-------------------------------|-------|-------|-------|-------|-----|
|x6 x0 x0 x0                    |  5.2  |       |       |       | slow PCIe x4  |
|x0 x6 x0 x0                    |       | 5.2   |       |       | slow PCIe x4  |
|x0 x0 x6 x0                    |       |       | 6.5   |       |     |
|x0 x0 x0 x6                    |       |       |       | 6.5   |     |
|x6 x6 x0 x0                    |  2.55 | 2.55  |       |       | slow PCIe x4  |
|x6 x0 x6 x0                    |  3.0  |       | 3.6   |       | partially slow PCIe |
|x6 x6 x6 x6                    |  2.0  | 2.0   | 2.6   | 2.6   | partially slow PCIe    |
|x6 x6 x6 x6                    |  2.0  | 2.0   | 2.6   | 2.6   | with irqbalance (no change)   |








