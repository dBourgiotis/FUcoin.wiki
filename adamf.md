/Java

/compile with mvn compile exec:java -Dexec.mainClass="fu_berlin.ds.Wallet"

Summary of what they did;

They presented an algorithm that solves the distributed commit problem within the FU-Coin network. Using two different phases for tentative objects to register as eligible and then letting nodes is expansive in messages. For systems with a high rate of conflicting transactions a simple 2PC algorithm might discard to many of them. Using this STM algorithm ensures that for each conflicting transaction nodes agree on one of them to proceed. The performance of current implementation should be improved before using in a productive environment.
