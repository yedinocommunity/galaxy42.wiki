# Network types

Summary of main data and names:

* mainnet - the normal network, fd42/16 - users should use this
* oldnet - stable version, fd43/16 - for long-term infrastructure, admins etc (see below **Using oldnet**)
* testnet - experiments, fd4400/24 - only for experiments (work in progress)

# Ports

Ports (watch out for taken ports when editing this ideas - see [[https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers]])

Current:

|Item        |Proto  |mainnet port|oldnet port|testnet port|
|------------|-----|-------|------|-------|
|For P2P wire|TCP  |   9042|  9043|   9041|
|For RPC     |TCP  |  42000| 42001|  42002|

Proposed:

|Item        |Proto  |mainnet port|oldnet port|testnet port|
|------------|-------|-------|------|-------|
|For P2P wire|TCP/UDP|   9042|  9043|   9044|
|For RPC     |TCP    |   9142|  9143|   9144|

# Using oldnet

Using oldnet:

Either create new separate user, e.g. `srv_galaxyold`, or take your normal user that runs Yedino e.g. `bob` or `srv_galaxy` and tell it to use other home-directory to use other configuration-directory to hold separate keys.

Use other HOME method:
```
cd ~/work/galaxy42-oldnet/galaxy42/build ; HOME=~/.config/antinet-HOME/oldnet ./tunserver.elf --home-env --peer 172.86.120.144:9043-fd43:33bd:7af8:2214:8bf2:1d71:504e:1665
 --peer 192.168.1.108:9043-fd43:e5ce:b6af:3920:29d2:4cb4:a662:f6df 192.168.1.66:19043-fd43:3fec:9268:c5f0:924f:9250:3585:7172 --port 9043 --rpc-port 42001 --set-prefix fd43   --d  
```

or skip the HOME= part and get:

```
cd ~/work/galaxy42-oldnet/galaxy42/build ; ./tunserver.elf --home-env --peer 172.86.120.144:9043-fd43:33bd:7af8:2214:8bf2:1d71:504e:1665
 --peer 192.168.1.108:9043-fd43:e5ce:b6af:3920:29d2:4cb4:a662:f6df 192.168.1.66:19043-fd43:3fec:9268:c5f0:924f:9250:3585:7172 --port 9043 --rpc-port 42001 --set-prefix fd43   --d  
```

Of course use `cd` to proper `build` directory where you builded Yedino (or use system-wide program without a cd command).

Also select proper peers from [[YedinoPeers#oldnet-fd43]]