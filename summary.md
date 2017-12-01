Summary of main data and names:

* mainnet - the normal network, fd42/16
* oldnet - stable version, fd43/16
* testnet - experiments, fd44/16

Ports

Current:

|Item|Proto|mainnet|oldnet|testnet|
|-|-|-|-|-|
|For P2P wire|TCP|9042|9043|?|
|For RPC|TCP|42000|42001|?|

Proposed:


|Item|Proto|mainnet|oldnet|testnet|
|-|-|-|-|-|
|For P2P wire|TCP|9042|9142|9242|
|For P2P wire|UDP|9042|9142|9242|
|For RPC|TCP|9043|9143|9243|
