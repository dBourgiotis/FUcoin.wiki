# Weekly meeting
- We'll have nodes and wallets

## Optional Ideas
- usecase: Teacher and students, coins for extra(+) / missed(-) homework
- backend offers RESTful API, JS/Angular frontend


## Wallets 
### Methods
- Join
    - initial join: gets assigned constant amount c of credits or your can decide for your own initial balance, propagates the wallet
    - rejoin: for the joining wallet, there is no difference between join/rejoin. The other wallets send back initial/backedUp state.
- Leave: 
- Transaction: 

### Properties
- UUID
- name
- balance
- lastTransactionDate
- creationDate
- backupWallets
- knownWallets

# Task: Prototype due to 26.11.2015
- implement Wallet + interface
   - action: join, (leave) transaction
- mainly use your assigned branches for information
- Java
- goal: get used to akka, gain understanding of requirements for interface 