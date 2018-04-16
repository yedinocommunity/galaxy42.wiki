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

```
cd ~/work/galaxy42-oldnet/galaxy42/build ; HOME=~/.config/antinet-HOME/oldnet ./tunserver.elf --home-env --peer 192.168.1.108:9043-fd43:e5ce:b6af:3920:29d2:4cb4:a662:f6df 192.168.1.66:19043-fd43:3fec:9268:c5f0:924f:9250:3585:7172 --port 9043 --rpc-port 42001 --set-prefix fd43   --d  
```
