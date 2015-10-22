Done by Larissa Zech and Benjamin Zengin, see [PDF](https://github.com/dimitrisMaf28/FUcoin/files/18544/FUCoin_Zech_Zengin.pdf)

## Bitcoin
Every user has Bitcoin core software and a digital wallet.
Complete transaction history is saved in block chain. -> security, consistency

## FUCoin
### General
- no block chain / cryptographical computations
- every participant has exactly one wallet and keeps that forever
- to join the network a user has to know the address to the statistics server
    - if no server is used, at least one participant of the network has to be known
- the server saves name, address, and initial balance and sends the list of participants
- further communication mainly happens between the active wallets
    - every wallet contains a list of participants and saves the states of some synchronizing wallets
- the user can start a transaction via the console
- the user can leave the framework via the console
    - the states of all synchronizing wallets is broadcasted to all participants, rejoin possible
- the statistics server is an optional participant which collects information about the network
    - if the state of a wallet changes, it is transmitted to the server. it ensures consistency -> sum of balances equals money supply

### Rejoin
- check if latest valid state is still in network
- user, that rejoins, gets a list of nodes from the server and searches for his/her wallet
    - arbitrary node is picked and queried for the wallet.
    - if wallet is available, it's sent back.
    - if not -> new UUID created and gossiping search (contains name of wallet, initiator and uuid) for wallet is sent to all known neighbours
    - all participants receive the message, no replication because of uuid
    - rejoining user doesn't know, when algorithm terminates -> timeout
    - if statistics server is used -> just query it for wallet

### Transactions to Unknown Wallets
- If wallet, that should receive a payment, is not part of the list of known nodes, no direct transaction is possible.
- solution: every transaction begins with TryTransaction message and a TTL (time to live) to your own wallet
- if receiver wallet is known, 2-phase commit is started
- if not: wallet forwards TryTransaction message to receiver node, if known, else arbitrary neighbour
- message is forwarded until wallet is found or TTL is 0. If TTL is expired, a TransactionFailed message is sent
- only one simultaneous transaction per user is allowed 

### 2-Phase Distributed Commit
- each wallet's balance is synchronized with a certain number of neighbour nodes -> ensures rejoin possible
- but: states must be consistent between nodes
- (one) solution: distributed commit -> increases probability that either all or none nodes change their state
- the user, that sends a payment, acts as the coordinator
.... details tbd ....

### Experiments
-> see pdf

## Conclusion
All tests were successful, but for the transaction server. problems remain.
Akka framework positive for communication, understanding of problems with statistics server not good.