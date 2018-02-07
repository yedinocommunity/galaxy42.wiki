New Benchmarks (2018)

# Document code

For each program (and most scripts) do:

* Document (in-code, and print to user)
* * main goal, in 1 sentence
* * author, maintainer
* * needed: programs, network setup  (and test it)
* * program results. For bench - what is generated: what info, file format, file location  (and test it)
* * what CODE-PATH is tested (eg: UDP read -> p2p verify -> e2e decrypt+verify -> TUN write)
* * bench level: low-level / medium-level / high-level

* Test:
* * write computer name (+version) - link to Wiki
* * follow "Results/Hints" from [[NetworkSpeed]] - use O3, run irq, etc - and see below

# Lab

* Run (e.g. on [[CompHarry]])
* * `sudo /home/CMD/ip-fiber` (Download from [[Ip-fiber|https://github.com/neodr/ip-fiber]])
* * `sudo /home/CMD/ip-fiber-irq-loop`  (leave in background) (Download from [[Ip-fiber|https://github.com/neodr/ip-fiber]])
* * `watch -d=permanent -n 1  cat /proc/interrupts`

TODO-ANYONE archive this scripts^


