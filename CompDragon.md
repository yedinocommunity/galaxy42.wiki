
# Hardware/Software

## v3

* v3a1 starting more detailed setup logging. 1 fiber card (with fan)

## v2

2018.01 (around) - patch to SPECTRE/MELTDOWN was applied; Possible performance loss.

## v1

```
Debian 9 amd64
Kernel from distro (e.g. 3.16.0-4-amd64, further updates to it not noted here)
"AMD FX(tm)-6300 Six-Core Processor"
12 GB RAM @667 MHz (broken speed) Corsair 2×4GB + other 2×4GB
MSI.970A-G43 (broken?)

Realtek RTL8169/8110 Family PCI Gigabit Ethernet NIC
Realtek RTL8111/8168 PCI Express Gigabit Ethernet controller
```

lstopo
```
Machine (12GB)
  Socket L#0
    L3 L#0 (8192KB) + L2 L#0 (2048KB) + L1i L#0 (64KB)
      L1d L#0 (16KB) + Core L#0 + PU L#0 (P#0)
      L1d L#1 (16KB) + Core L#1 + PU L#1 (P#1)
    L3 L#1 (8192KB)
      L2 L#1 (2048KB) + L1i L#1 (64KB)
        L1d L#2 (16KB) + Core L#2 + PU L#2 (P#2)
        L1d L#3 (16KB) + Core L#3 + PU L#3 (P#3)
      L2 L#2 (2048KB) + L1i L#2 (64KB)
        L1d L#4 (16KB) + Core L#4 + PU L#4 (P#4)
        L1d L#5 (16KB) + Core L#5 + PU L#5 (P#5)
  HostBridge L#0
    PCIBridge
      PCI 1002:68f9
        GPU L#0 "card0"
        GPU L#1 "controlD64"
    PCI 1002:4391
      Block L#2 "sr0"
      Block L#3 "sda"
      Block L#4 "sdb"
      Block L#5 "sdc"
      Block L#6 "sdd"
    PCIBridge
      PCI 10ec:8169
        Net L#7 "eth0"
    PCIBridge
      PCI 10ec:8168
        Net L#8 "eth1"
```

