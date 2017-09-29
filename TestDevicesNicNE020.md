# Item

For our tests, we are using network card **Network Effect NE020**, that is a 10 Gbit internet card.
(We use it with a 10 Gbit fiber transceiver module).

It reports (lspci) as **NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC) (rev 04)**.

Card type is : **NE020 TBIRD 1** (according to firmware updater - TryFirmwareLinux1), also known as **sfp (iris10gig)**.

We guess it is _perhaps_ **E10G81GF2SR** model(?).

Sticker on back: "acriir0740a038"; Text on the main chip "**NE0200000E3**"

Transceiver is  **jxp-01swaa1** [DataSheet](http://elcodis.com/parts/6430900/JXP-01SWAA1.html) (is XFP according to it's vendor... while this NIC vendor Intel claims card is SFP?? hmm).

# Status

Can't get it to work on Linux yet (**help wanted**).

[Drivers from intel](https://downloadcenter.intel.com/search?keyword=NetEffect)

Linux:
* lspci - OK
* ifconfig - OK
* ethtool - strange? counters work; but shows no port (no FIBER)
* arp/ping - no (no packets are seen on other side, not even arp query arrive)
* layer1 - not sure, don't see light (phone camera)
* ideas:
** update firmware from Intel ... failed, this SFP is not supported? See below TryFirmwareLinux1

Windows:
 * windows 7 install (using windows 2012 drivers) - fail with code 39 - cannot load driver
 * windows 7 install (using windows 2008 dirvers) - fail with code 10 - cannot start device

***

# TryFirmwareLinux1

Update failed.

```nes_ee.sh -i```
shown info:

```
root@wolf:~/nic_ne020/neteffect_firmware_PXE_3_23# bash nes_ee.sh -i 
x:1
1:-i
2:
3:
01:00.0 Ethernet controller: NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC) (rev 04)
Card type is : NE020 TBIRD 1
00: 78 16 00 01 07 00 10 00 04 00 00 02 10 00 80 00
NetEffect card in PCI-e
nes_mac_type=0100
nes_mach_type=64
nes_ee_prog=nesEeprom64
nes_card_typ=2
nes_card_type=02
nes_num_ports=1
Driver is loaded.
NE020 TBIRD 02 is compatible with eeprom.
nes_ee_compatible=1


currname=EE641-18-0203.hex
 EEprom file name conventions   
 
EE641-07-0203.hex
EE641-23-0203.hex
EE645-66-0203.hex
  ^^^ ^^  
  ||| ||  
  ||| ++-- port type-[phy type]
  ||| ++--------- 07-[1]cx4(dover10gig) *
  ||| ++--------- 09-[5]hp(puma1gig)
  ||| ++--------- 09-[6]hp(puma10gig)
  ||| ++--------- 12-[2]cat5(quatro1gig)
  ||| ++--------- 18-[3]sfp(iris10gig)
  ||| ++--------- 20-[4]sfp+(argus10gig)
  ||| ++--------- 22-[7]ibmBCH(gladius10gig)
  ||| ++--------- 23-[8]sfp+(argus10gigRevD) *
  ||| ++--------- 66-[9]cisco(conchkey10gig) *
  |||                                                   
  ||+------number ports:1-1 port, 5-2 ports, 9-4 ports  
  ||                                                    
  |+-------clock speed:4-333 MHz, 6-375 MHz             
  |                                                     
  +--------always 6                                     
 
Information on card is :
------------------------
fw_ver=2_22
ee_ver=2_03
no_port=1
port_0=3
port_1=3
port_2=0
port_3=0
mem_free=0
pxe=0x0
```

and failure on update with
```bash nes_ee.sh -a```
is:

```
# bash nes_ee.sh -a  
x:1
1:-a
2:
3:
01:00.0 Ethernet controller: NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC) (rev 04)
Card type is : NE020 TBIRD 1
00: 78 16 00 01 07 00 10 00 04 00 00 02 10 00 80 00
NetEffect card in PCI-e
nes_mac_type=0100
nes_mach_type=64
nes_ee_prog=nesEeprom64
nes_card_typ=2
nes_card_type=02
nes_num_ports=1
Driver is loaded.
NE020 TBIRD 02 is compatible with eeprom.
nes_ee_compatible=1


currname=EE641-18-0203.hex
Original eeprom version on card is:
Eeprom revision: 2.03

ls: nie ma dostępu do 'EE641-18-02*.hex': Nie ma takiego pliku ani katalogu
eeprom file : 
EEprom file not found. () Exiting
```

***

# fileinfo

**neteffect_firmware_PXE_3_23.zip**
from https://downloadcenter.intel.com/downloads/eula/18645/NetEffect-Ethernet-Server-Cluster-Adapters-EEPROM-Firmware-Updates?httpDown=https%3A%2F%2Fdownloadmirror.intel.com%2F18645%2Feng%2Fneteffect_firmware_PXE_3_23.zip
sha512: 
e8f5978103b139040a9cfed5b1af1af73024094b921b3750fa0e5b2d61af3e93bf0e696952650b583d3d626b97d9d7d156dfabd33248c57a465c2159b3fae308

private backup (password number: pass_pub_mesh1) - http://meshnet-users.tk/paste/p/holw/o-neteffect_firmware_PXE_3_23_zip_gpg.gpg

***

# Details

Neteffect
NE020
 modul 
jxp-01swaa1

```
lsmod | egrep 'iw_nes|e1000'
iw_nes                167936  0
ib_core               208896  2 ib_umad,iw_nes
libcrc32c              16384  1 iw_nes
e1000e                245760  0
ptp                    20480  1 e1000e
```
# ibaddr
ibwarn: [6990] umad_init: can't read ABI version from /sys/class/infiniband_mad/abi_version (No such file or directory): is ib_umad module loaded?

# lspci

lspci: 01:00.0 Ethernet controller: NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC) (rev 04)

```01:00.0 Ethernet controller: NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC) (rev 04)
        Subsystem: NetEffect NE020 10Gb Accelerated Ethernet Adapter (iWARP RNIC)
        Control: I/O+ Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0, Cache Line Size: 64 bytes
        Interrupt: pin A routed to IRQ 16
        Region 0: Memory at fa000000 (64-bit, non-prefetchable) [size=4K]
        Region 2: Memory at f8000000 (64-bit, non-prefetchable) [size=32M]
        Capabilities: [40] Power Management version 3
                Flags: PMEClk- DSI+ D1- D2- AuxCurrent=0mA PME(D0-,D1-,D2-,D3hot-,D3cold-)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [50] MSI: Enable- Count=1/1 Maskable- 64bit+
                Address: 0000000000000000  Data: 0000
        Capabilities: [60] Express (v1) Legacy Endpoint, MSI 00
                DevCap: MaxPayload 256 bytes, PhantFunc 0, Latency L0s <4us, L1 <32us
                        ExtTag- AttnBtn- AttnInd- PwrInd- RBE+ FLReset-
                DevCtl: Report errors: Correctable- Non-Fatal- Fatal- Unsupported-
                        RlxdOrd- ExtTag- PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 128 bytes, MaxReadReq 512 bytes
                DevSta: CorrErr- UncorrErr+ FatalErr- UnsuppReq+ AuxPwr- TransPend-
                LnkCap: Port #0, Speed 2.5GT/s, Width x8, ASPM L0s, Exit Latency L0s <1us, L1 <2us
                        ClockPM- Surprise- LLActRep- BwNot- ASPMOptComp-
                LnkCtl: ASPM Disabled; RCB 64 bytes Disabled- CommClk+
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 2.5GT/s, Width x8, TrErr- Train- SlotClk+ DLActive- BWMgmt- ABWMgmt-
        Kernel driver in use: iw_nes
        Kernel modules: iw_nes


```

/sys/class/net/enp1s0f0:

```
addr_assign_type:0
address:00:12:55:02:3c:bc
addr_len:6
broadcast:ff:ff:ff:ff:ff:ff
carrier:1
carrier_changes:2
device/subsystem_device:0x0100
device/vendor:0x1678
device/d3cold_allowed:1
grep: device/resource0: Błąd wejścia/wyjścia
device/msi_bus:1
device/device:0x0100
grep: device/rescan: Brak dostępu
device/local_cpulist:0-3
device/power/runtime_active_kids:0
device/power/runtime_suspended_time:0
grep: device/power/autosuspend_delay_ms: Błąd wejścia/wyjścia
device/power/runtime_enabled:forbidden
device/power/runtime_active_time:330848
device/power/control:on
device/power/async:enabled
device/power/runtime_usage:2
device/power/runtime_status:active
device/numa_node:-1
device/resource:0x00000000fa000000 0x00000000fa000fff 0x0000000000140204
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x00000000f8000000 0x00000000f9ffffff 0x0000000000140204
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/resource:0x0000000000000000 0x0000000000000000 0x0000000000000000
device/class:0x020000
grep: device/reset: Brak dostępu
device/net/enp1s0f0/netdev_group:0
device/net/enp1s0f0/addr_len:6
device/net/enp1s0f0/flags:0x1003
device/net/enp1s0f0/statistics/rx_nohandler:0
device/net/enp1s0f0/statistics/tx_fifo_errors:0
device/net/enp1s0f0/statistics/rx_frame_errors:0
device/net/enp1s0f0/statistics/rx_missed_errors:0
device/net/enp1s0f0/statistics/collisions:0
device/net/enp1s0f0/statistics/tx_aborted_errors:0
device/net/enp1s0f0/statistics/tx_dropped:0
device/net/enp1s0f0/statistics/tx_carrier_errors:0
device/net/enp1s0f0/statistics/rx_crc_errors:0
device/net/enp1s0f0/statistics/tx_errors:0
device/net/enp1s0f0/statistics/tx_packets:62
device/net/enp1s0f0/statistics/rx_compressed:0
device/net/enp1s0f0/statistics/rx_fifo_errors:0
device/net/enp1s0f0/statistics/tx_bytes:9977
device/net/enp1s0f0/statistics/rx_over_errors:0
device/net/enp1s0f0/statistics/rx_length_errors:0
device/net/enp1s0f0/statistics/rx_dropped:0
device/net/enp1s0f0/statistics/rx_errors:0
device/net/enp1s0f0/statistics/multicast:0
device/net/enp1s0f0/statistics/tx_window_errors:0
device/net/enp1s0f0/statistics/rx_packets:0
device/net/enp1s0f0/statistics/tx_heartbeat_errors:0
device/net/enp1s0f0/statistics/rx_bytes:0
device/net/enp1s0f0/statistics/tx_compressed:0
device/net/enp1s0f0/gro_flush_timeout:0
device/net/enp1s0f0/mtu:1500
device/net/enp1s0f0/dormant:0
device/net/enp1s0f0/link_mode:0
grep: device/net/enp1s0f0/phys_port_id: Operacja nie obsługiwana
device/net/enp1s0f0/power/runtime_active_kids:0
device/net/enp1s0f0/power/runtime_suspended_time:0
grep: device/net/enp1s0f0/power/autosuspend_delay_ms: Błąd wejścia/wyjścia
device/net/enp1s0f0/power/runtime_enabled:disabled
device/net/enp1s0f0/power/runtime_active_time:0
device/net/enp1s0f0/power/control:auto
device/net/enp1s0f0/power/async:disabled
device/net/enp1s0f0/power/runtime_usage:0
device/net/enp1s0f0/power/runtime_status:unsupported
device/net/enp1s0f0/duplex:full
device/net/enp1s0f0/dev_port:0
device/net/enp1s0f0/queues/tx-0/byte_queue_limits/limit_min:0
device/net/enp1s0f0/queues/tx-0/byte_queue_limits/inflight:0
device/net/enp1s0f0/queues/tx-0/byte_queue_limits/limit:0
device/net/enp1s0f0/queues/tx-0/byte_queue_limits/limit_max:1879048192
device/net/enp1s0f0/queues/tx-0/byte_queue_limits/hold_time:1000
device/net/enp1s0f0/queues/tx-0/tx_timeout:0
device/net/enp1s0f0/queues/tx-0/xps_cpus:0
device/net/enp1s0f0/queues/tx-0/tx_maxrate:0
device/net/enp1s0f0/queues/rx-0/rps_cpus:0
device/net/enp1s0f0/queues/rx-0/rps_flow_cnt:0
grep: device/net/enp1s0f0/phys_switch_id: Operacja nie obsługiwana
device/net/enp1s0f0/proto_down:0
device/net/enp1s0f0/operstate:up
device/net/enp1s0f0/broadcast:ff:ff:ff:ff:ff:ff
device/net/enp1s0f0/speed:10000
device/net/enp1s0f0/addr_assign_type:0
device/net/enp1s0f0/type:1
device/net/enp1s0f0/tx_queue_len:1000
device/net/enp1s0f0/carrier_changes:2
device/net/enp1s0f0/name_assign_type:4
device/net/enp1s0f0/iflink:3
grep: device/net/enp1s0f0/phys_port_name: Operacja nie obsługiwana
device/net/enp1s0f0/dev_id:0x0
device/net/enp1s0f0/ifindex:3
device/net/enp1s0f0/address:00:12:55:02:3c:bc
device/net/enp1s0f0/uevent:INTERFACE=enp1s0f0
device/net/enp1s0f0/uevent:IFINDEX=3
device/net/enp1s0f0/carrier:1
device/driver_override:(null)
Plik binarny device/config pasuje do wzorca
device/local_cpus:f
device/modalias:pci:v00001678d00000100sv00001678sd00000100bc02sc00i00
device/enable:1
grep: device/remove: Brak dostępu
device/infiniband/nes0/hca_type:NES020
device/infiniband/nes0/ports/1/cap_mask:0x00950000
device/infiniband/nes0/ports/1/link_layer:Ethernet
device/infiniband/nes0/ports/1/lid:0x1
device/infiniband/nes0/ports/1/counters/symbol_error:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/excessive_buffer_overrun_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_data:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/link_error_recovery:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/VL15_dropped:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_xmit_constraint_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_xmit_discards:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_switch_relay_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_xmit_data:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/local_link_integrity_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/link_downed:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_packets:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_xmit_wait:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_remote_physical_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_constraint_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_rcv_errors:N/A (no PMA)
device/infiniband/nes0/ports/1/counters/port_xmit_packets:N/A (no PMA)
device/infiniband/nes0/ports/1/sm_sl:0
device/infiniband/nes0/ports/1/rate:10 Gb/sec (4X)
device/infiniband/nes0/ports/1/lid_mask_count:0
device/infiniband/nes0/ports/1/pkeys/0:0x0000
device/infiniband/nes0/ports/1/state:4: ACTIVE
grep: device/infiniband/nes0/ports/1/gid_attrs/types/0: Zły argument
grep: device/infiniband/nes0/ports/1/gid_attrs/ndevs/0: Zły argument
device/infiniband/nes0/ports/1/gids/0:0012:5502:3cbc:0000:0000:0000:0000:0000
device/infiniband/nes0/ports/1/sm_lid:0x0
device/infiniband/nes0/ports/1/phys_state:0: <unknown>
device/infiniband/nes0/power/runtime_active_kids:0
device/infiniband/nes0/power/runtime_suspended_time:0
grep: device/infiniband/nes0/power/autosuspend_delay_ms: Błąd wejścia/wyjścia
device/infiniband/nes0/power/runtime_enabled:disabled
device/infiniband/nes0/power/runtime_active_time:0
device/infiniband/nes0/power/control:auto
device/infiniband/nes0/power/async:disabled
device/infiniband/nes0/power/runtime_usage:0
device/infiniband/nes0/power/runtime_status:unsupported
device/infiniband/nes0/node_type:4: RNIC
device/infiniband/nes0/sys_image_guid:0012:5502:3cbc:0000
device/infiniband/nes0/hw_rev:4
device/infiniband/nes0/board_id:NES020 Board ID
device/infiniband/nes0/node_guid:0012:5502:3cbc:0000
device/infiniband/nes0/uevent:NAME=nes0
device/infiniband/nes0/fw_ver:2.22
device/irq:16
device/broken_parity_status:0
device/dma_mask_bits:64
device/uevent:DRIVER=iw_nes
device/uevent:PCI_CLASS=20000
device/uevent:PCI_ID=1678:0100
device/uevent:PCI_SUBSYS_ID=1678:0100
device/uevent:PCI_SLOT_NAME=0000:01:00.0
device/uevent:MODALIAS=pci:v00001678d00000100sv00001678sd00000100bc02sc00i00
device/consistent_dma_mask_bits:64
device/subsystem_vendor:0x1678
grep: device/resource2: Błąd wejścia/wyjścia
dev_id:0x0
dev_port:0
dormant:0
duplex:full
flags:0x1003
gro_flush_timeout:0
ifindex:3
iflink:3
link_mode:0
mtu:1500
name_assign_type:4
netdev_group:0
operstate:up
grep: phys_port_id: Operacja nie obsługiwana
grep: phys_port_name: Operacja nie obsługiwana
grep: phys_switch_id: Operacja nie obsługiwana
power/runtime_active_kids:0
power/runtime_suspended_time:0
grep: power/autosuspend_delay_ms: Błąd wejścia/wyjścia
power/runtime_enabled:disabled
power/runtime_active_time:0
power/control:auto
power/async:disabled
power/runtime_usage:0
power/runtime_status:unsupported
proto_down:0
queues/tx-0/byte_queue_limits/limit_min:0
queues/tx-0/byte_queue_limits/inflight:0
queues/tx-0/byte_queue_limits/limit:0
queues/tx-0/byte_queue_limits/limit_max:1879048192
queues/tx-0/byte_queue_limits/hold_time:1000
queues/tx-0/tx_timeout:0
queues/tx-0/xps_cpus:0
queues/tx-0/tx_maxrate:0
queues/rx-0/rps_cpus:0
queues/rx-0/rps_flow_cnt:0
speed:10000
statistics/rx_nohandler:0
statistics/tx_fifo_errors:0
statistics/rx_frame_errors:0
statistics/rx_missed_errors:0
statistics/collisions:0
statistics/tx_aborted_errors:0
statistics/tx_dropped:0
statistics/tx_carrier_errors:0
statistics/rx_crc_errors:0
statistics/tx_errors:0
statistics/tx_packets:62
statistics/rx_compressed:0
statistics/rx_fifo_errors:0
statistics/tx_bytes:9977
statistics/rx_over_errors:0
statistics/rx_length_errors:0
statistics/rx_dropped:0
statistics/rx_errors:0
statistics/multicast:0
statistics/tx_window_errors:0
statistics/rx_packets:0
statistics/tx_heartbeat_errors:0
statistics/rx_bytes:0
statistics/tx_compressed:0
tx_queue_len:1000
type:1
uevent:INTERFACE=enp1s0f0
uevent:IFINDEX=3
```

Supported by INFIBAND driver? https://cateee.net/lkddb/web-lkddb/INFINIBAND.html


***
