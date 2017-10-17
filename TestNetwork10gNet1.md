Our first working [over] 10 GBit.

On 2017.10.13

Cables (lc-lc 50/125, multimode), (orange)

* cable "1" (the one with white cable at socket ends) - is in socket closer to PCI-Express pins end of card

* cable "2" (the one with white/yellow cable at socket ends) - is in the other socket

Computers

(on 2017-10-17 cards were swapped due to testing after overheat)

* CardA in Computer [[CompDragon]], has [[TestDevicesNX3031_HP]]-CR1R-78:e3:b5:f5:23:44-78:e3:b5:f5:23:40)
* * card itself has serial number CR...1R
* * **192.168.113.16**/24 on cable "2"(yellow+white) is eth4, PHYAD: 1, MAC 78:e3:b5:f5:23:44
* * **192.168.114.16**/24 on cable "1" is eth5, PHYAD: 0, MAC 78:e3:b5:f5:23:40
* seems this card can more easily achieve 6.5 + 6.5 Gbps when using both modules at once

* CardB in Computer [[CompWolf]], has [[TestDevicesNX3031_HP-ZQ3R-80:c1:6e:a9:5d:58-80:c1:6e:a9:5d:5c]]
* * card itself has serial number ZQ...3R
* * **192.168.113.32**/24 on cable "2"(yellow+white) is enp1s0f1, PHYAD: 1
* * **192.168.114.32**/24 cable "1" is enp1s0f0  - PHYAD: 0

Commands

Dragon

```
ip address add 192.168.113.16 dev eth3
ip route add 192.168.113.0/24 dev eth3

ip address add 192.168.114.16 dev eth2
ip route add 192.168.114.0/24 dev eth2

ifconfig eth2 mtu 9000
ifconfig eth3 mtu 9000
```





 