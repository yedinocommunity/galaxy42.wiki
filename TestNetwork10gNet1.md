Our first working [over] 10 GBit.

On 2017.10.13

* Computer [[CompDragon]] has [[TestDevicesNX3031_HP]]

* Computer [[CompWolf]] has [[TestDevicesNX3031_HP]] also

Cables (lc-lc 50/125, multimode), (orange)

* cable "1" (the one with white cable at socket ends) - is in socket closer to PCI-Express pins end of card

* cable "2" (the one with white/yellow cable at socket ends) - is in the other socket


in Dragon
```
[  673.891309] eth2: Device temperature 93 degrees C exceeds operating range. Immediate action needed.
[  673.947368] eth3: Device temperature 93 degrees C exceeds operating range. Immediate action needed.
[  874.475180] eth2: Device temperature 100 degrees C exceeds maximum allowed. Hardware has been shut down.
[  874.543239] eth3: Device temperature 100 degrees C exceeds maximum allowed. Hardware has been shut down.
```

**needs external cooling**


lspci

```
01:00.0 Ethernet controller: NetXen Incorporated NX3031 Multifunction 1/10-Gigabit Server Adapter (rev 42)
        Subsystem: Hewlett-Packard Company NC522SFP Dual Port 10GbE Server Adapter
        Flags: bus master, fast devsel, latency 0, IRQ 24
        Memory at f6200000 (64-bit, non-prefetchable) [size=2M]
        Memory at f4000000 (64-bit, non-prefetchable) [size=32M]
        Expansion ROM at f6400000 [disabled] [size=64K]
        Capabilities: [40] MSI-X: Enable+ Count=64 Masked-
        Capabilities: [80] Power Management version 3
        Capabilities: [a0] MSI: Enable- Count=1/32 Maskable- 64bit+
        Capabilities: [c0] Express Endpoint, MSI 00
        Capabilities: [100] Advanced Error Reporting
        Capabilities: [140] Device Serial Number 59-69-46-61-6e-48-73-75
        Kernel driver in use: netxen_nic

01:00.1 Ethernet controller: NetXen Incorporated NX3031 Multifunction 1/10-Gigabit Server Adapter (rev 42)
        Subsystem: Hewlett-Packard Company NC522SFP Dual Port 10GbE Server Adapter
        Flags: bus master, fast devsel, latency 0, IRQ 24
        Memory at f6000000 (64-bit, non-prefetchable) [size=2M]
        Memory at f2000000 (64-bit, non-prefetchable) [size=32M]
        Capabilities: [40] MSI-X: Enable+ Count=64 Masked-
        Capabilities: [80] Power Management version 3
        Capabilities: [a0] MSI: Enable- Count=1/32 Maskable- 64bit+
        Capabilities: [c0] Express Endpoint, MSI 00
        Capabilities: [100] Advanced Error Reporting
        Capabilities: [140] Device Serial Number 59-69-46-61-6e-48-73-75
        Kernel driver in use: netxen_nic
```





 