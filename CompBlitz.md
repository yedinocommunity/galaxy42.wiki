Hp ProLiant Dl580 Gen7 server

4* Intel Xenon E7-4807
64Gb RAM
4*NX3031 network adapter (1Gb) 

# Speed compare

Test: Build Galaxy:

```export THREADS=4____ ; ccache -C ; rm -rf testtask ; git clone --branch=v0.3.3a https://github.com/yedino/galaxy42 testtask && cd testtask && time ./do ; echo "compiler=$CC" ;```  
Setup this test by first clonning same repo/tag, and doing ./install as root.  
Write down THREADS used, and compiler used.  

Task      |Detail|Threads| Computer Host | Guest VM | Time |
|---------|------|-------|---------------|-------------------|------|
|Build Galaxy|gcc|48??| CompBlitz, Debian 10 | (on host)  | ??? seconds |
|Build Galaxy|gcc|48??| CompBlitz, Debian 10 | VM Debian 10 | ??? seconds |
|Build Galaxy|clang|6| CompWiedz-v1, Windows | CompWDeb9, Debian 9 | ??? seconds |
|Build Galaxy|clang|4| CompFenix, Debian 9 | Game2016, Debian 9 | ??? second |
|Build Galaxy|clang|4| CompWolf, Debian 9 | (on host) | ??? second |
