# Documentation Summary
see: [doc](https://github.com/dimitrisMaf28/FUcoin/wiki/FUCoin:-Design-and-Implementation-of-a-Bitcoin-system)

# Code

## General
- written in C#
- wallets have names and actorRefs
- wallets have backup copies of other wallets, have a list of known wallets and a list of wallets to sync to

## Abstract Wallet
### Messages
- `ActionJoin(String node)`: Join the network through known participant/wallet
- `ActionJoinAnswer(IActorRef statserver, Map<String, IActorRef> someNeighbors)`: Returns known neighbours and/or local neighbours
- `ActionStoreOrUpdate(name, amount)`: Push state of wallet to another participant
- `ActionInvalidate(name)`: Delete a stored wallet from another participant
- `ActionReceiveTransaction(amount)`: Send (>0) or receive (<0) money
- `ActionSearchWalletReference(name)`: Search a wallet by name (to perform transaction on it)
- `ActionSearchWalletReferenceAnswer(address)`: Return wallet reference, akka-style string which can be transformed to an ActorRef
- `ActionSearchMyWallet(name)`: Search for your own wallet
- `ActionSearchMyWalletAnswer(address)`: Return found wallet
- `ActionUpdateStatistics(Map<string, int>wallets, Map<string, IActorRef> neighbours)`: Update statistics server
 
### Methods
- `Address`: Return akka String-> ActorRef
- `Leave`: pushes backedUpNeigbours to other neighbours etc.

### Properties
- `knownNeighbours`: Dictionary wallet name -> ActorRef
- `localNeighbours`: Dictionary<name, ActorRef>; nodes which to synchronize to
- `backedUpNeigbours`: Dict<string, int>; all wallets that synchronize to current wallet
- `statisticsServer`: ActorRef
- `name`: wallet name
- `amount`: current balance