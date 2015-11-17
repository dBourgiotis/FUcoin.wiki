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
- It should be percitent. Only save your own balance. Not other wallets' balance.

### First idea: Duplicate all information completely amongst all nodes/wallets. Already too specific algorithm? If not, then information might be lost, if 9 nodes of a 10 nodes network leave.
- Transactions are only possible with nodes, that are present in the network.
- It is not needed to store the balance of other nodes.

### Transaction confirmation required? -> Only send money, no requests.
- Transactions with positive/negative amount
- no confirmation/acceptance

### Initial Amounts
- Either add from outside, or __initial value__.

### Neighbourlist
- only talk to neighbours that you know until ONE knows the answer.
- max. ammount of neighbour list
- when does the network get partioned? -> Play with parameters as TTL, list length in resp. to network size
- idea: when I don't know enough people > min, I ask my neighbours for their neighbours.

## Assumptions
- all processes and communication are completely correct, not communication gets lost.
- TTL for transaction, neighbours.
- nodes know, what wallets they want to make transactions to. -> wallet uids are external input
- where do initial neighbours come from

