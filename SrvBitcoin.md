To use Bitcoin (bitcoin core node) via Yedino, you can create following bitcoin.conf

Typically you want to have (remove prune if you have over ~300 GB of hdd space)
```
daemon=1
prune=3000
```

And paste this nodes - (for mainnet, the normal Bitcoin network)

```
addnode=fd42:e5ca:4e2a:cd13:5435:5e4e:45bf:e4da
addnode=fd43:e5ce:b6af:3920:29d2:4cb4:a662:f6df
addnode=fd42:957b:41b3:8570:b270:ef27:627e:914c
addnode=fd43:e255:3615:75ad:9cb0:d87a:2b58:3d75
addnode=fd42:7ee3:ca49:f2a0:46f2:580a:36ae:4c43
addnode=fd42:7609:d58d:8dbd:ff62:5dfb:4423:9e89
addnode=fd42:2574:bcac:fc0f:b311:518d:45a8:6fea
```

Or this nodes for testnet (there is bitcoin testnet running there)

```
addnode=fd42:c6b0:a906:8596:4f47:1112:ecff:f955
addnode=fd42:9288:db10:f1a8:29ee:28bf:17bf:a630
addnode=fd42:957b:41b3:8570:b270:ef27:627e:914c
addnode=fd43:e255:3615:75ad:9cb0:d87a:2b58:3d75
addnode=fd42:2574:bcac:fc0f:b311:518d:45a8:6fea
```

See details on [[YedinoServices]]