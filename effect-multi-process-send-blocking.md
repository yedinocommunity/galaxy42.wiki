
When sending through 10 Gbps card like [[NX3031|TestDevicesNX3031_HP]], from 1-thread program ([[asio_send_block]] git=b39804e) then to get max performance, you need to run more then 1 instance of the program.

Test: [[CompHarry]] sends using ([[asio_send_block]] git=b39804e) to [[CompDragon]] (testing incomming speed via `glances`).
We observe speed on sender using `glances`.

|Processes|Sending speed on Harry|Receiving speed on Dragon on the card|remarks|
|--------|------------|------------|---|
|1       |6.52 Gbit/s (in Glances)|6.42 Gbit/s (in Glances)||
|2       |8.69 Gbit/s (in Glances)|6.65 Gbit/s (in Glances)||
|3       |9.27 Gbit/s (in Glances)|9.27 Gbit/s (in Glances)||
|4       |9.27 Gbit/s (in Glances)|9.27 Gbit/s (in Glances)|(same as above)

So, optimal speed here is achieved at 3 processes.