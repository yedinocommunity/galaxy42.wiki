Environment:
Dragon (6 cores, HP NX3031 FibreChannel 10GBit with IP 192.168.113.16, ipref Version: 2.0.9) -> Blitz (48 cores, HP NX3031 FibreChannel 10GBit with IP 192.168.113.200, ipref Version 2.0.10)

Setup:
Dragon: ipref -s

Case 1)
Blitz: iperf -c 192.168.113.16 -P 4                 
------------------------------------------------------------
Client connecting to 192.168.113.16, TCP port 5001
TCP window size:  325 KByte (default)
------------------------------------------------------------
[  5] local 192.168.113.200 port 58850 connected with 192.168.113.16 port 5001
[  3] local 192.168.113.200 port 58844 connected with 192.168.113.16 port 5001
[  4] local 192.168.113.200 port 58846 connected with 192.168.113.16 port 5001
[  6] local 192.168.113.200 port 58848 connected with 192.168.113.16 port 5001
[ ID] Interval       Transfer     Bandwidth
[  5]  0.0-10.0 sec  2.82 GBytes  2.42 Gbits/sec
[  3]  0.0-10.0 sec  2.78 GBytes  2.39 Gbits/sec
[  4]  0.0-10.0 sec  2.83 GBytes  2.43 Gbits/sec
[  6]  0.0-10.0 sec  2.86 GBytes  2.45 Gbits/sec
[SUM]  0.0-10.0 sec  11.3 GBytes  *9.69 Gbits/sec*

Case 2)
iperf -c 192.168.113.16 -P 6 
------------------------------------------------------------
Client connecting to 192.168.113.16, TCP port 5001
TCP window size:  325 KByte (default)
------------------------------------------------------------
[  8] local 192.168.113.200 port 58862 connected with 192.168.113.16 port 5001
[  3] local 192.168.113.200 port 58852 connected with 192.168.113.16 port 5001
[  5] local 192.168.113.200 port 58856 connected with 192.168.113.16 port 5001
[  6] local 192.168.113.200 port 58858 connected with 192.168.113.16 port 5001
[  4] local 192.168.113.200 port 58854 connected with 192.168.113.16 port 5001
[  7] local 192.168.113.200 port 58860 connected with 192.168.113.16 port 5001
[ ID] Interval       Transfer     Bandwidth
[  8]  0.0-10.0 sec  1.84 GBytes  1.58 Gbits/sec
[  3]  0.0-10.0 sec  1.89 GBytes  1.62 Gbits/sec
[  5]  0.0-10.0 sec  1.87 GBytes  1.61 Gbits/sec
[  7]  0.0-10.0 sec  1.83 GBytes  1.57 Gbits/sec
[  6]  0.0-10.0 sec  1.80 GBytes  1.55 Gbits/sec
[  4]  0.0-10.0 sec  1.87 GBytes  1.60 Gbits/sec
[SUM]  0.0-10.0 sec  11.1 GBytes  *9.53 Gbits/sec*