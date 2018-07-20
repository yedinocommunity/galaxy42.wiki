
|TestName|Date|Topic/Page|Subject|Result|Programs|Computers|Commands|Notes/misc|
|-|-|-|-|-|-|-|-|-|
|TestNr_LK_1|2018.07.17|[[PerformanceLab]]|fiberlink simple speed|9600 Mbps@TCP|iperf|[[CompBlitz]] to [[CompDragon]]||-|

|TestName|Date|Topic/Page|Subject|Result|Programs|Computers|Commands|Notes/misc|
|-|-|-|-|-|-|-|-|-|
|TestNr_LK_2|2018.07.19|[[PerformanceLab]]|fiberlink simple speed|6900 Mbps@TCP|send_asio_block|[[CompDragon]] to [[CompBlitz]]|Monitoring: bmon -b -p ens11f0, Test: $( ./asio_send_block CompDragon 5555 8000 foo 8972 -1 40 -1 ) x N |CPU ~ 10%|
