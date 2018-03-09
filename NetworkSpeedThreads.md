# 🚚 Old article

This is old - for updates see [[PerformanceLab]] instead.

# Tools

# Results

* (9K, no-crypto) 1 thread works best when on any PU, other than IRQ's PU


```
watch -d cat /proc/interrupts
```
# Tests

## Tests-part-1

[[CompDragon]]

```
eth2 = CPU4  (sybl 5)
eth3 = CPU2  (sybl 3)
```

|[[testnr]]|threads, PU-cores|speed Mbps|thread-pin|info|details|
|-|-|-|-|-|-|
|Dragon_20171024_122030|6,2|10500| - |bad: 3 sockets|`THR=6 WF=512 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=3 wire_ios=3 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport`|
|Dragon_20171024_122405|6,2|11200|2,4,2,4,2,4|bad: 3 sockets|`THR=6 WF=512 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=3 wire_ios=3 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=2,4,2,4,2,4`
|Dragon_20171024_123630|6,2|12150|3,5,3,5,3,5|bad: 3 sockets|`THR=6 WF=512 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=3 wire_ios=3 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=3,5,3,5,3,5`

# Tests-part-2

Added script to set IRQ.

```
eth2 = **CPU0**  (sybl CPU1)
eth3 = **CPU2**  (sybl CPU3)
```

[[CompDragon]]
`while true ; do   for IRQ in 88 89 90 91 ; do echo 01 > /proc/irq/$IRQ/smp_affinity; done  ;   for IRQ in 92 93 94 95; do echo 04 > /proc/irq/$IRQ/smp_affinity; done  ; sleep 0.2 ; done`

[[CompHarry]]
`while true ; do   for IRQ in 82 83 84 85 ; do echo 01 > /proc/irq/$IRQ/smp_affinity; done  ;   for IRQ in 86 87 88 89 ; do echo 04 > /proc/irq/$IRQ/smp_affinity; done  ; sleep 0.2 ; done`

|[[testnr]]|threads, PU-cores|speed Mbps|thread-pin|info|details|
|-|-|-|-|-|-|
|Dragon_20171027_142716|6,2|10400|same as IRQ|bad: 3 sockets|`THR=6 WF=512 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=3 wire_ios=3 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,2,0,2,0,2`
|Dragon_20171027_145322|6,2|10400|same as IRQ|ok 1 socket|`THR=6 WF=170 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,2,0,2,0,2`
|Dragon_20171027_143800|6,2|10500|same as IRQ|less WF|`THR=6 WF=32 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,2,0,2,0,2`
|^ Harry_20171027_153030|6,2|11700|same as IRQ||^
|Dragon_20171027_144017|6,2|11950|sybling to IRQ|less WF|`THR=6 WF=32 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=1,3,1,3,1,3`
|^ Harry_20171027_153920|6,2|12500 +-|sybling to IRQ||^
|Dragon_20171027_144445|6,2|12500|outside IRQ||`THR=6 WF=32 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,4,5,4,5`
|^ Harry_20171027_154127 (YT1)|6,2|12800 +-|outside IRQ|same but on Harry|^
|^ Harry_20171030_175700 (YT2)|6,2|4100 **@1500m**|outside IRQ|same but sender does @1500m; WF=128 best|`THR=6 WF=128 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,4,5,4,5`
|Dragon_20171027_145920|2,2|9100|outside IRQ|less THR|`THR=2 WF=32 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,4,5,4,5`
|^ Harry_20171027_154600|2,2|10000 +-|outside IRQ||^
|Harry_20171027_160300|8,4|12400 +-|outside IRQ|WF=64..128 optimal for 4 PU use| `THR=8 WF=64 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,6,7,4,5,6,7`
|Harry_20171030_180902 (YT3)|8,4|0.3 **@100**|outside IRQ|^ like above but **@100**| `THR=8 WF=64 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,6,7,4,5,6,7`
|Harry_20171027_160600|8,4|8400 +-|outside IRQ|strand is still slower| `THR=8 WF=64 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_strand mport wire_cpu=4,5,6,7,4,5,6,7
|Harry_20171027_161700|8,4|6800 +-|outside IRQ|all cores| `THR=8 WF=64 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,1,2,3,4,5,6,7
|Harry_20171027_161900|8,4|6800 +- @9000m CRY=0|outside IRQ|all cores without pinning| `THR=8 WF=64 CRY=0; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport

# Crypto

CRY=-1 (crypto=-1, that is: Salsa20 encrypt).
Speed was tested few times and we get median from results.
Example command: 
```
for i in 0.1 0.2 0.5 1.0 1.0 1.0 ; do sleep $i ; THR=1 WF=64 CRY=-1; timeout 13 ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=7    &> x ; tail -n 1 x ; done ; echo ; echo ; echo ; beep
```

|[[testnr]]|threads, PU-cores|speed Mbps|thread-pin|info|details|
|-|-|-|-|-|-|
|Harry_20171102_152600|4,4|9300 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=4 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=1,3,5,7
|Harry_20171102_153000|6,6|9400 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=6 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=1,3,4,5,6,7
|Harry_20171102_153100|8,8|8600 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=8 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,1,2,3,4,5,6,7
|Harry_20171102_153200|4,4|9700 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=4 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,6,7
|Harry_20171102_153300|3,3|9800 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=3 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=5,6,7
|Harry_20171102_153400|3,3|9900 +- @9000m CRY=-1|outside IRQ|all cores pinned| `THR=3 WF=32 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=5,6,7
|Harry_20171102_153500|4,4|2300 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=4 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=1,3,5,7
|Harry_20171102_153530|6,6|2300 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=6 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=1,3,4,5,6,7
|Harry_20171102_1533600|8,8|1200 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=8 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=0,1,2,3,4,5,6,7
|Harry_20171102_153630|4,4|2400 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=4 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=4,5,6,7
|Harry_20171102_153700|3,3|2500 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=3 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=5,6,7
|Harry_20171102_153800|3,3|2500 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=3 WF=32 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=5,6,7
|Harry_20171102_153900|2,2|3400 +- @1500m CRY=-1|outside IRQ|all cores pinned| `THR=2 WF=64 CRY=-1; ./tunserver.elf --mode-bench 192.168.1.107 2125 crypto=$CRY wire_buf=$WF wire_sock=1 wire_ios=1 wire_ios_thr=$THR tuntap_weld=1 tuntap_sock=1 tuntap_ios=1 tuntap_ios_thr=1 tuntap_weld_sleep=1 tuntap_block mt_mutex mport wire_cpu=6,7