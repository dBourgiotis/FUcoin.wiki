## FUCoin Components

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
The `ActualWallet` is saved at another participant's `backedUpNeighbors`. The object is serialized and sent