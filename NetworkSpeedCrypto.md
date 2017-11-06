Crypto speeds, part of [[NetworkSpeed]]

Poly1305 Verify ([[https://download.libsodium.org/doc/advanced/poly1305.html]])

* When benchmarking code uses lambda and class-template, instead direct hard-wired function, it seems to perhaps slow down by up to 3%
* For sizes smaller then ~1500 it is quite important to have size `N*64`. Especially avoid `N×64+1`.
* 1472 (ipv4) is a "round" (N×64) size
* Best speed could be: **5.48 Gbps on AMD** for **@8960** messages (fitting into 9000m MTU).
* On **Intel** best speed seems to reach 14.5 @1472 and **18.5 Gbps** **@8960** Test WDeb9_20171103_040600

# HMAC Auth on AMD Harry 1 thread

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

# HMAC Auth on Intel (CompWDeb9)

[[CompWDeb9]] gitrev 98f027de009d4a64347aa6443ccc93c24a16eb38 (cmake `Release`)

```
Test WDeb9_20171103_040600
Speed auth_poly1305 msg_size: 64 Gbit/s: 2.84936
Speed auth_poly1305 msg_size: 128 Gbit/s: 4.62815
Speed auth_poly1305 msg_size: 512 Gbit/s: 10.9128
Speed auth_poly1305 msg_size: 1472 Gbit/s: 14.5866
Speed auth_poly1305 msg_size: 8960 Gbit/s: 18.635
Speed auth_poly1305 msg_size: 17920 Gbit/s: 18.6769
Speed auth_poly1305 msg_size: 35840 Gbit/s: 17.7177
Speed auth_poly1305 msg_size: 65536 Gbit/s: 18.9067
```

```
Speed veri_poly1305 msg_size: 64 Gbit/s: 2.49414
Speed veri_poly1305 msg_size: 128 Gbit/s: 4.09515
Speed veri_poly1305 msg_size: 512 Gbit/s: 9.6206
Speed veri_poly1305 msg_size: 1472 Gbit/s: 14.6289
Speed veri_poly1305 msg_size: 8960 Gbit/s: 17.349
Speed veri_poly1305 msg_size: 17920 Gbit/s: 16.3638
Speed veri_poly1305 msg_size: 35840 Gbit/s: 18.551
Speed veri_poly1305 msg_size: 65536 Gbit/s: 17.9637
```

More tests on WDeb9_20171103_051500 on gitrev 0619c8a005d92503cb3cb5decf04176b39136b7e
```
Speed decrypt_salsa20 msg_size: 64 Gbit/s: 2.87722
Speed decrypt_salsa20 msg_size: 128 Gbit/s: 3.26636
Speed decrypt_salsa20 msg_size: 512 Gbit/s: 6.43738
Speed decrypt_salsa20 msg_size: 1472 Gbit/s: 6.09409
Speed decrypt_salsa20 msg_size: 8960 Gbit/s: 6.93667
Speed decrypt_salsa20 msg_size: 17920 Gbit/s: 6.94583
Speed decrypt_salsa20 msg_size: 35840 Gbit/s: 6.9173
Speed decrypt_salsa20 msg_size: 65536 Gbit/s: 7.036
```

# Experiment details
Harry_20171102_203105  
All [results](https://github.com/yedinocommunity/pictures/blob/master/data/crypto_bench/poly1305_st/Harry_v1/results.txt).
![chart](https://raw.githubusercontent.com/yedinocommunity/pictures/master/data/crypto_bench/poly1305_st/Harry_v1/poly_auth.jpg)

Harry_20171106_172605  
All [results](https://github.com/yedinocommunity/pictures/blob/master/data/crypto_bench/poly1305_mt/Harry_v1/poly_auth_results.txt).
![chart](https://raw.githubusercontent.com/yedinocommunity/pictures/master/data/crypto_bench/poly1305_mt/Harry_v1/poly_auth_46d6d1bbe22cd5e8d138af4047e9223d15631467.jpg)

## Harry_20171102_203202 "Bench Slowdown due to lambda?"

Between git rev 7ff3a6ddd2ed9058215c476729e73d36aa77698b and 5346e8df52e54dc6b4e794a1ab67d4e23460b56a ([repo](https://github.com/rfree-d/galaxy42))
5346e8df52e54dc6b4e794a1ab67d4e23460b56a version is about 2.5% faster.

