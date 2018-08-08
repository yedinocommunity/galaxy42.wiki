Hp ProLiant Dl580 Gen7 server

4* Intel Xenon E7-4807
64Gb RAM
4*NX3031 network adapter (1Gb)

Since around 2018.02.01

# Used in tests

Used in interesting tests, including: [[effect-multi-module-slowdown]] | [[effect-multi-process-send-blocking]]

# Supported
* Red Hat Enterprise Linux 7 (and older) [[check this|http://h17007.www1.hpe.com/us/en/enterprise/servers/supportmatrix/redhat_linux.aspx#footnotes]]


# Hardware/Software

## v2
* 2018.08.08 added nx3031-1 network card in free PCI-E slot (partID p17xND3K9), removed Radeon graphic card to make enough space

## v1

* v1a3 2018.07.15 various setup changes (and a firewall etc)
* v1a2 Around 2018.05, new admin

Since start was using SPECTRE/MELTDOWN patched kernel.

# Speed compare

Test: Build Galaxy:

Edit THREADS and CC/CXX/CPP env variables and run:
```export THREADS=4____ ; ccache -C ; rm -rf testtask ; git clone --branch=v0.3.3a https://github.com/yedino/galaxy42 testtask && cd testtask && time ./do ; echo "compiler=$CC" ; $CC --version  ;```  
Setup this test by first clonning same repo/tag, and doing ./install as root.  
Write down THREADS used, and compiler used.  

Task      |Detail|Threads| Computer Host | Guest VM | Time |
|---------|------|-------|---------------|-------------------|------|
|Build Galaxy|gcc v7.3|48| CompBlitz, Debian 10 | (on host)  | 48.7 seconds |
|Build Galaxy|gcc v7.3|32| CompBlitz, Debian 10 | VM Debian 10 | 310 seconds |
|Build Galaxy|gcc v7.3|32| CompBlitz, Debian 10 | (on host)| 63 seconds |
|Build Galaxy|gcc v7.3|24| CompBlitz, Debian 10 | qemu Debian| 63 seconds |
|Build Galaxy|clang 3.8|6| CompWiedz-v1, Windows | CompWDeb9, Debian 9 | 244 seconds |
|Build Galaxy|gcc v6.3.0|8| CompFenix, Debian 9 | Game2016, Debian 9 | 316 second |
|Build Galaxy|clang v3.8.1|4| CompWolf, Debian 9 | (on host) | 351 second |

# Slots, expansions

Slots (PCIe etc) as numbered according to doc. on the metal cover of computer.

* Main expansion card
* * "Slot 2" - most far away (from PSU) - PCIe2, x4 (short!)
* * "Slot 4" - the other wide PCIe - PCIe2, x8
* * "Slot 6" - most close (to PSU) - PCIe2, x8

# lstopo

```
# lstopo
Machine (63GB total)
  NUMANode L#0 (P#0 16GB)
    Package L#0 + L3 L#0 (18MB)
      L2 L#0 (256KB) + L1d L#0 (32KB) + L1i L#0 (32KB) + Core L#0
        PU L#0 (P#0)
        PU L#1 (P#24)
      L2 L#1 (256KB) + L1d L#1 (32KB) + L1i L#1 (32KB) + Core L#1
        PU L#2 (P#1)
        PU L#3 (P#25)
      L2 L#2 (256KB) + L1d L#2 (32KB) + L1i L#2 (32KB) + Core L#2
        PU L#4 (P#2)
        PU L#5 (P#26)
      L2 L#3 (256KB) + L1d L#3 (32KB) + L1i L#3 (32KB) + Core L#3
        PU L#6 (P#3)
        PU L#7 (P#27)
      L2 L#4 (256KB) + L1d L#4 (32KB) + L1i L#4 (32KB) + Core L#4
        PU L#8 (P#4)
        PU L#9 (P#28)
      L2 L#5 (256KB) + L1d L#5 (32KB) + L1i L#5 (32KB) + Core L#5
        PU L#10 (P#5)
        PU L#11 (P#29)
    HostBridge L#0
      PCIBridge
        PCI 4040:0100
          Net L#0 "enp4s0f0"
        PCI 4040:0100
          Net L#1 "enp4s0f1"
        PCI 4040:0100
          Net L#2 "enp4s0f2"
        PCI 4040:0100
          Net L#3 "enp4s0f3"
      PCIBridge
        PCI 4040:0100
          Net L#4 "ens11f0"
        PCI 4040:0100
          Net L#5 "ens11f1"
      PCIBridge
        PCI 4040:0100
          Net L#6 "ens9f0"
        PCI 4040:0100
          Net L#7 "ens9f1"
      PCIBridge
        PCI 103c:323a
          Block(Disk) L#8 "sda"
      PCIBridge
        PCI 1002:515e
          GPU L#9 "renderD128"
          GPU L#10 "card0"
          GPU L#11 "controlD64"
      PCI 8086:3a20
        Block(Removable Media Device) L#12 "sr0"
  NUMANode L#1 (P#1 16GB) + Package L#1 + L3 L#1 (18MB)
    L2 L#6 (256KB) + L1d L#6 (32KB) + L1i L#6 (32KB) + Core L#6
      PU L#12 (P#6)
      PU L#13 (P#30)
    L2 L#7 (256KB) + L1d L#7 (32KB) + L1i L#7 (32KB) + Core L#7
      PU L#14 (P#7)
      PU L#15 (P#31)
    L2 L#8 (256KB) + L1d L#8 (32KB) + L1i L#8 (32KB) + Core L#8
      PU L#16 (P#8)
      PU L#17 (P#32)
    L2 L#9 (256KB) + L1d L#9 (32KB) + L1i L#9 (32KB) + Core L#9
      PU L#18 (P#9)
      PU L#19 (P#33)
    L2 L#10 (256KB) + L1d L#10 (32KB) + L1i L#10 (32KB) + Core L#10
      PU L#20 (P#10)
      PU L#21 (P#34)
    L2 L#11 (256KB) + L1d L#11 (32KB) + L1i L#11 (32KB) + Core L#11
      PU L#22 (P#11)
      PU L#23 (P#35)
  NUMANode L#2 (P#2 16GB) + Package L#2 + L3 L#2 (18MB)
    L2 L#12 (256KB) + L1d L#12 (32KB) + L1i L#12 (32KB) + Core L#12
      PU L#24 (P#12)
      PU L#25 (P#36)
    L2 L#13 (256KB) + L1d L#13 (32KB) + L1i L#13 (32KB) + Core L#13
      PU L#26 (P#13)
      PU L#27 (P#37)
    L2 L#14 (256KB) + L1d L#14 (32KB) + L1i L#14 (32KB) + Core L#14
      PU L#28 (P#14)
      PU L#29 (P#38)
    L2 L#15 (256KB) + L1d L#15 (32KB) + L1i L#15 (32KB) + Core L#15
      PU L#30 (P#15)
      PU L#31 (P#39)
    L2 L#16 (256KB) + L1d L#16 (32KB) + L1i L#16 (32KB) + Core L#16
      PU L#32 (P#16)
      PU L#33 (P#40)
    L2 L#17 (256KB) + L1d L#17 (32KB) + L1i L#17 (32KB) + Core L#17
      PU L#34 (P#17)
      PU L#35 (P#41)
  NUMANode L#3 (P#3 16GB) + Package L#3 + L3 L#3 (18MB)
    L2 L#18 (256KB) + L1d L#18 (32KB) + L1i L#18 (32KB) + Core L#18
      PU L#36 (P#18)
      PU L#37 (P#42)
    L2 L#19 (256KB) + L1d L#19 (32KB) + L1i L#19 (32KB) + Core L#19
      PU L#38 (P#19)
      PU L#39 (P#43)
    L2 L#20 (256KB) + L1d L#20 (32KB) + L1i L#20 (32KB) + Core L#20
      PU L#40 (P#20)
      PU L#41 (P#44)
    L2 L#21 (256KB) + L1d L#21 (32KB) + L1i L#21 (32KB) + Core L#21
      PU L#42 (P#21)
      PU L#43 (P#45)
    L2 L#22 (256KB) + L1d L#22 (32KB) + L1i L#22 (32KB) + Core L#22
      PU L#44 (P#22)
      PU L#45 (P#46)
    L2 L#23 (256KB) + L1d L#23 (32KB) + L1i L#23 (32KB) + Core L#23
      PU L#46 (P#23)
      PU L#47 (P#47)
```


# Working on improxing NX3031 performance

## Ideas. TODO

https://wiki.pdl.cmu.edu/pub/OpenCloud/CloudManuals/NetXen_Users_Guide_rev40_01-07-09.pdf

[ ] CPU bottle?

[ ] Edit `/etc/sysctl.conf` try: 
```
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.optmem_max = 524287
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 87380 16777216
net.core.netdev_max_backlog = 250000
net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_sack = 1
net.ipv4.tcp_low_latency = 0
net.ipv4.tcp_window_scaling = 1
net.ipv4.tcp_moderate_rcvbuf = 1
net.ipv4.route.flush = 1
```

[ ] MSI

[ ] MSIx
