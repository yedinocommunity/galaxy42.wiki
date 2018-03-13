effect multi module slowdown

When sending through 10 Gbps card like [[TestDevicesNX3031_HP]], UDP 8972 (MTU 9000), then if we send through 2 modules instead of 1 module, then the total summarized speed across modules does not increase much.

As if some limiting factor applies to both modules on card.

|Sending processes|card0mod0|card0mod1|card1mod0|card1mod1|