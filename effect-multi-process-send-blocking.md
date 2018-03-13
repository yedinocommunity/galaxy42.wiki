
When sending through 10 Gbps card like [[NX3031|TestDevicesNX3031_HP]], UDP 8972 (MTU 9000), from 1-thread program ([[asio_send_block]] git=b39804e) then to get max performance, you need to run more then 1 instance of the program.

# Tested on CompHarry as sender

Tests (on 2018-03-13) : [[CompHarry]]-v2 sends using ([[asio_send_block]] git=b39804e) to [[CompDragon]] (testing incomming speed via `glances`).
We observe speed on sender using `glances`.

|Processes|Sending speed on Harry|Receiving speed on Dragon on the card|remarks|
|--------|------------|------------|---|
|1       |6.52 Gbit/s (in Glances)|6.42 Gbit/s (in Glances)||
|2       |8.69 Gbit/s (in Glances)|8.69 Gbit/s (in Glances)||
|3       |9.27 Gbit/s (in Glances)|9.27 Gbit/s (in Glances)||
|4       |9.27 Gbit/s (in Glances)|9.27 Gbit/s (in Glances)|(same as above)

So, optimal speed here is achieved at 3 processes.

# Tested on CompBlitz as sender

Tests (on 2018-03-13) : [[CompBlitz]] sends using ([[asio_send_block]] git=d7cd9c) to [[CompDragon]] (testing incomming speed via `glances`).
We observe speed on sender using `glances`.

Optimize: none besides MTU=9000 (no IRQ settings, no other special settings).

Command on Blitz: `./asio_send_block 192.168.113.16 9000 999000 foo 8972 -1` (and identical command for more other instances, just running in other shells).

|Processes|Sending speed on Harry|Receiving speed on Dragon on the card|remarks|
|--------|------------|------------|---|
|1       | 2.46 Gbit/s (in Glances)| 2.41 Gbit/s (in Glances)||
|2       | 3.84 Gbit/s (in Glances)| 3.87 Gbit/s (in Glances)||
|3       | 5.27 Gbit/s (in Glances)| 5.30 Gbit/s (in Glances)||
|4       | 6.13 Gbit/s (in Glances)| 6.13 Gbit/s (in Glances)||
|6       | 6.68 Gbit/s (in Glances)| 6.68 Gbit/s (in Glances)|This is optimal|
|20       | 6.68 Gbit/s (in Glances)| 6.68 Gbit/s (in Glances)||
|48       | 6.40 Gbit/s (in Glances)| 6.40 Gbit/s (in Glances)|a bit worse. 48 is the number of hw-threads on Blitz|

Optimal speed at 6 processes.

