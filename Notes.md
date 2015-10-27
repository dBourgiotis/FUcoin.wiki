## Interface
- User + Wallet / Wallet
- Save known Users / Wallets
- Save other Wallets' state backup
- Optional statistics server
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

##### Java
- implement `UntypedActor`, override message methods (i.e. onReceive, ...)
    - `unhandled` method for unmatched messages
- `Props`: immutable, thus shareable, configuration class including deployment information
- `Creator`: static factory class for creating new actor instances
- `Inbox`: can receive multiple replies and watch other actors' lifecycle
- Actor Lifecycle:
    - ![Actor Lifecycle](http://doc.akka.io/docs/akka/2.4.0/_images/actor_lifecycle.png)
- `Restart Hooks`: Are called on restart by overriding preRestart/postRestart
    - `preRestart`: Exception that led to restart is available -> clean up possible
    - `postRestart`: Also called with Exception
    - Restart only replaces actor, mailbox is maintained
- Also `Stop Hook` available
- `Actor Selection`: actors have unique paths, can be looked up using absolute/relative and logical/physical paths
    - always better to use `ActorRef` instead of `Actor Selection`, if available
    - `resolveOne` returns `Future` of the matching `ActorRef`
- Messages can be any Object that *must* be immutable (can't be enforced)