## Wallet
- `Block`: List of transactions, each has:
    - source/dest -> ActorRef
    - `amountFromSourceToDest`
    - getters/setters each
- `name`
- `currentAmount`
- `onReceive`: Different cases with `instanceof` message
    - init message -> new wallet
    - transaction: +/- amount

## Main
- Transaction handling implemented for three different cases
