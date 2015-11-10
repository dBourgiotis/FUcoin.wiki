## General
- written in Java
- no documentation available
- use 2-phase commit for transactions

## GUI
- `WalletCreator`: Create new Wallet (not finished)
- `Main`: Connect to an akka system

## Wallet
- `WalletPointer` class: AddressWrapper for wallets, can return address as string

## Actions
- All actions have separate classes:
    - FindWalletResponseAction
    - InvalidateAction
    - InvokeExitAction
    - InvokeFindWalletAction
    - InvokePerformTransactionAction
    - InvokeStoreOrUpdateAction
    - JoinAction
    - JoinActionRespond
    - PerformTransactionAction
    - StoreOrUpdateAction
    - TransactionPerformedAction
    - WaitForAnswerAction
    - WaitForPerformAction
    - abortDone
    - commitDone
    - commitError
    - commitFail
    - commitReady
    - doCommit
    - prepareForCommit