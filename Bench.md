New Benchmarks (2018)

For each program (and most scripts) do:

* Document (in-code, and print to user)
* * main goal, in 1 sentence
* * what CODE-PATH is tested (eg: UDP read -> p2p verify -> e2e decrypt+verify -> TUN write)
* * author, maintainer
* * bench level: low-level / medium-level / high-level
* * needed: programs, network setup  (and test it)
* * generated: what info, file format, file location  (and test it)

* Test:
* * write computer name (+version) - link to Wiki
* * follow "Results/Hints" from [[NetworkSpeed]] - use O3, run irq, etc - and see below

# Lab

* Run (e.g. on [[CompHarry]])
* * `sudo /home/CMD/ip-fiber`
* * `sudo /home/CMD/ip-fiber-irq-loop`  (leave in background)
* * `watch -d=permanent -n 1  cat /proc/interrupts`

TODO-ANYONE archive this scripts^


