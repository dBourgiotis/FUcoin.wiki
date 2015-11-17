## Plans
- First practical experience
   - Everyone has 3 repos, first implementation
   - Due to 26th of November
   - better understanding of requirements, akka framework, no gui yet
   - wallet vs node
- java
- tests: implement two algorithms, and back and forth between algorithm<->interface as integratnion test
- a long meeting before christmas, so we have tasks for christmas

## Questions 
### Is there gonna be percistence? Network gone -> information lost?
It should be percitent. Only save your own balance. Not other wallets' balance.
### First idea: Duplicate all information completely amongst all nodes/wallets. Already too specific algorithm? If not, then information might be lost, if 9 nodes of a 10 nodes network leave.
- how long is the neighbour list?
- 
### Transaction confirmation required? -> Only send money, no requests.

### 

Either add from outside, or initial value.

Only transactions with nodes in the network.

only talk to neighbours that you know until ONE knows the answer.

max. ammount of neighbour list
when does the network get partioned, 

all processes and communication are completely correct.

TTL for transaction, neighbours.

nodes know, what wallets they want to make transactions to.

no confirmation.

if I know not enough people, i ask other people for their neighbours.