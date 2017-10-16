# Report / Blog

## Roadmap for future

* Near future
* * Finish fast performance research (with full end-to-end speeds, hopefully above 2Gbps)
* * Release stable version (oldloop)
* Next
* * Finish newloop based on the new performance research
* * Release stable fast version (newloop)
* * GUI peer settings (whitelist/blacklist, autoconnect, using seeds)
* * Seed servers (public internet)
* After that
* * Score counting
* * Route finding
* * Various usecases re small or big mesh
* * GUI official releases
* Later
* * Tokens
* * Support in GUI for all this functions

## Done 2017-10-16

![main window of new nicer gui](https://github.com/yedinocommunity/pictures/blob/master/mainWindowNice.PNG)

![recv speed test wire](https://raw.githubusercontent.com/yedinocommunity/pictures/master/testnetwork_rev_20171016.png)


* Tools for Multi-Threading
* * TSAN, ASAN sanitizers more integrated
* * Debugged few MT mistakes/UBs, created utils to work on them (e.g. to trigger tsan - socket + variable; socket+strand)
* * mutex vs strand tests
* * threads count, affinity, tests

* GUI
* * Can connect RPC, change RPC target
* * Add Peers / Del Peer
* * works on MacOS X, and on Windows

* RPC
* * JSON protocol extending (events, id, re)
* * Add Peer / Del Peer
 
* Security
* * process CAP flags / set UID - Linux - we now properly drop root ASAP, and retain only needed privileges and drop then a bit later too

* Fast multi-threaded Wire (p2p) and TUN support
* * tools to research speeds (send/receive, net model, bench)
* * setting thread affinity
* * researching speeds, settings - https://github.com/yedinocommunity/galaxy42/wiki/NetworkSpeed

* Supporting stable network (other prefix, fd43...)

* Various fixes

* Platforms
* * Windows - MSVC update
* * Supporting Kali Linux

* Internal and tests
* * Community *wiki* on github - https://github.com/yedinocommunity/galaxy42/wiki
* * own *Rocketchat* https://chat.meshnet.pl/ - also via Yedino - https://g.chat.meshnet.pl
* * Testing with 10gbps LAN - [[TestDevicesNX3031_HP]]

