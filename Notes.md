## Interface
- User + Wallet / Wallet
- Save known Users / Wallets
- Save other Wallets' state backup
- Methods: Transaction, Rejoin, Leave, Join, SaveBackup

## Akka Framework
### General
- Scalable real-time transaction processing
- Actor Model
- event-driven, asynchronous -> distributed
- _let it crash_ semantics
- fault tolerance by supervisor hierachies
- messages can be saved -> persistence
- usage:
    - library
    - sbt (scala dependency manager)
    - Typesafe ConductR (dependencies, deployment)

### Actors
No need for explicit locking and thread management

#### Java
- implement `UntypedActor`, override message methods (i.e. onReceive, ...)
    - `unhandled` method for unmatched messages
- `Props`: immutable, thus shareable, configuration class including deployment information
- `Creator`: static factory class for creating new actor instances
- `Inbox`: can receive multiple replies and watch other actors' lifecycle
