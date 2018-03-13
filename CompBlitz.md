Hp ProLiant Dl580 Gen7 server

4* Intel Xenon E7-4807
64Gb RAM
4*NX3031 network adapter (1Gb)

Since around 2018.02.01

# Used in tests

Used in interesting tests, including: [[effect-multi-module-slowdown]] | [[effect-multi-process-send-blocking]]

# Hardware/Software

## v1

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

