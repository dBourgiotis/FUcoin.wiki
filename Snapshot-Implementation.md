## FUCoin Components
Done by Alexander Stein and Jakob Warkotsch, see [PDF](https://github.com/dimitrisMaf28/FUcoin/files/18546/ausarbeitung.pdf)

### Wallet
Wallets are participants of the FUCoin network. They consist of:
- **`ActucalWallet`**: has balance and can perform transactions
- **`localNeighbors`**: list of other wallets to which a direct connection exists
- **`backedUpNeighbors`**: map of wallet names to `ActualWallets`, which contain saved `ActualWallet`-object states

### Join
Joins consist of two steps and allow a wallet to join a new network.

**First step**:
    Wallet, that wants to join, gets address of wallet, that is a member of the network, and sends an `ActionJoin`.

**Second step**:
    The receiver wallet adds the new wallet to its `localNeighbors` and sends back its `localNeighbors` to the joining wallet, which saves them.

### SoterOrUpdate
The `ActualWallet` is sent to another participant and saved at their `backedUpNeighbors`. If already existent, it's overwritten.

### Invalidate
The sender of a Invalidate message can delete his/her wallet's entry from the receiver's `backedUpNeighbors`

### Transaction
Sender reduces their ballance by value, receiver increases. `Transactions` can have positive and negative values.

### SearchMyWallet
All `localNeighbors` are queried for a wallet and look for it in their backedUpNeighbors. If found, the sender replaces their wallet by the found version.

### Command Line Interface
example: `transfer WalletA 20`

### Statistics Server
The statistics server receives all participants' `backedUpNeighbors` and `ActualWallet` and can always check, if a state (balance) in the `backedUpNeighbors` does not equal the `ActualWallet`.

## Conclusion:
- Akka has a very steep learning curve, very complex, problems for example with configuring TCP connections.
- Message exchange between participants that are not `localNeighbors` is hard. They only used an easy solution without gossiping.
- Ideas: Use different message types or use UUIDs for Snapshots