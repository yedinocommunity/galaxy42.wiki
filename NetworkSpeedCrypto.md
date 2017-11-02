Crypto speeds, part of [[NetworkSpeed]]

Poly1305 Verify ([[https://download.libsodium.org/doc/advanced/poly1305.html]])

* When benchmarking code uses lambda and class-template, instead direct hard-wired function, it seems to perhaps slow down by up to 3%
* For sizes smaller then ~1500 it is quite important to have size `N*64`. Especially avoid `N×64+1`.
* 1472 (ipv4) is a "round" (N×64) size
* Best speed could be: 5.48 Gpps for 8960 messages (fitting into 9000m MTU).

|[[TestNr]]           |     Operation        | Threads | Speed Gbps |  @msg_size    |  comp  | notes |
|---------------------|----------------------|---------|------------|---------------|--------|--------|
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 2.0 Gbps    | @64-1         | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 2.4 Gbps    | @64           | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 1.9 Gbps    | @64+1         | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 4.98 Gbps    | @1024-1      | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 5.0 Gbps    | @1024         | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 4.93 Gbps    | @1024+1      | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 5.22 Gbps    | @1472        | [[CompHarry]]-v1 | 
|Harry_20171102_203105|Auth (Poly1305 HMAC)  | no, ST  | 5.48 Gbps    | @8960        | [[CompHarry]]-v1 | max, bigger block size does not help



# Experiment details

## Harry_20171102_203202 "Bench Slowdown due to lambda?"

Between git rev `...` and `...` (repo ...)

`...`

