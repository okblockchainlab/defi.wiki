## Balancer protocol is designed to be composable and has a few types of pools: 
### Private Pools 
where the only owner can contribute liquidity and `has full permissions over the pool`, being able to update any of its parameters. 

### Shared Pools 
where the pool’s tokens, weights, and fees are permanently set and `the pool creator has no special privileges`. Anyone may add liquidity to shared pools and `ownership of the pool’s liquidity is tracked with a specific token called BPT - Balancer Pool Token`. 

### Smart Pools 
which are a variation of a private pool where the controller is a smart contract, allowing for any arbitrary logic/restrictions on how pool parameters can be changed. Smart pools may also accept liquidity from anyone and issue BPTs to track ownership.