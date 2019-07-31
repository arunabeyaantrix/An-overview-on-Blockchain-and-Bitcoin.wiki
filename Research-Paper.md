# An Overview On Blockchain and Cryptocurrency

[Download Pdf.](https://drive.google.com/open?id=1ScsEow6W4bh1RsaphktORLrcFKPIhzbR)

Authors : ARUNDEV, ALLWIN THOMAS JOHN, MEENU NB 

## Abstract


The need for authentication and authorization of various systems and its information in this digital world led to a rapid rise in the blockchain technology graph. The technology started from small document applications and now acquired a major position in the top emerging technologies. The technology opens up a whole new world for hobbyists and collectors: the digital world. We can own a rare piece of digital art, a playing card, action figures, digital avatars on the blockchain. Blockchain was the first successful area which provided digital ownership without any centralized authority. It also provided transparency of the whole process by displaying every change over time as blocks. Many companies started their blockchain to cope with existing digital challenges such as JPM coin by  JPMorgan Chase. This technology has a wide range of potential applications including finance, medical titles, and land titles. In this paper, firstly, we are analyzing the basic idea of blockchain and how it emerged through time. Secondly, we are going through the digital revolution of bitcoin and cryptocurrency and the whole process of secured transactions. Thirdly, we are dealing with the creation and mining of bitcoin. Toward the end, we cite an open-source platform named Ethereum and hyperledger. This research paper aims at providing a basic idea of blockchain technology and provides helpful information for future exploring.

 

Keywords: cryptocurrency, consensus, bitcoin, blockchain, ethereum, hyperledger.

## Introduction


Blockchain can be considered as a  decentralized, computational and information sharing platform which allows multiple domains to participate on a random decision-making process. It is simply a collection of secured, time-stamped and immutable blocks of data where each block are interconnected using cryptographic principles.

The blockchain can be either permissioned or permissionless model. Permissionless model is suitable for open control-free financial applications like cryptocurrency while permissioned model is suitable for business applications like a smart contract. The technology behind blockchain is governed by the distributed ledger, consensus algorithms, and cryptography and digital signatures. Blockchains work like a public ledger where every node in the system contains a local copy of global data sheet and all the local copies are identical. The system is what which ensure the consistency among the local copies, this is what we refer to as public ledger, where historical information of the database is available for everyone and that can be used for future computation. 

Before the introduction of blockchain technology, we used centralized services. The major disadvantages with the centralized system are a single point of failure can shut the whole system down.  The data in centralized systems are stored in one place which makes it easy for hackers to target it. Another important feature of blockchain is its transparency the data in blockchain are visible to all the users and the data are also secured using cryptographic techniques like hashing. One of the major applications of blockchain technology is cryptocurrencies which is a digital currency that is out of control of the government. The blockchain technology gains its popularity after the introduction of a white paper by Satoshi Nakamoto on cryptocurrencies. Bitcoin is only one of several hundred applications that use blockchain technology today.


## Historical Aspects


The whole idea of blockchain started in 1991 by Stuart Haber and W. Scott Stornetta. They implemented a system that included a secured chain of blocks that stored timestamp documents so that they could not be backdated or tampered with. In 1992, this design was modified by Bayer, Haber, and Stornetta which incorporated Merkle trees to store multiple documents in one block. Reusable Proof-of-Work (RPOW) was an invention by Hal Finney intended as a prototype for digital cash based on Nick Szabo's theory of collectibles. RPOW was a significant early step in the history of digital cash and was a precursor to Bitcoin. Although never intended to be more than a prototype, RPOW was a very sophisticated piece of software that would have been capable of serving a huge network, had it caught on.

In 2008, a decentralized, peer to peer and electronic cash system broke out which was named bitcoin by Satoshi Nakamoto. On 3rd January 2009, bitcoin arose when the first bitcoin block was mined by Satoshi Nakomoto, which had a reward of 50 bitcoins. The world’s first bitcoin transaction broke out on 12th January 2009 where the first recipient was Hal Finney who received 10 bitcoins from Satoshi Nakamoto. In 2013, a programmer and co-developer of the bitcoin magazine, Vitalik Buterin, stated that a scripting language is essential to build decentralized applications using bitcoin. Failing to gain agreement in the blockchain community, he introduced a new blockchain-based distributed computing platform, Ethereum, that featured a scripting functionality called smart contracts. Blockchain technology is now gaining a lot of mainstream attention and it is used in a wide variety of applications.

## Bitcoin

In 2009, a group of hackers under a person named Satoshi Nakamoto proposed a peer to peer and a decentralized financial system called ‘ Bitcoin ’, and he published it. Bitcoin comes under the area of cryptocurrency which is a familiar topic and is a permissionless blockchain model.

Cryptocurrency is a medium of digital currency which can be used for financial transactions without any central bank control. Nakamoto published it without revealing his name because it is a system which is not under control of any authority, if it was developed under known individual or a specific organization then end users may think that the developer is getting a profit by this. He took advantage of the user’s weaken faith in the financial banking system to introduce bitcoin. The main advantage of bitcoin is its transparency, ie, transactions can be done without any limit or restriction with less fee or no fee, and also during transactions, there is no need of providing user’s details. The user can adopt any public ledger and cryptocurrency algorithms will provide security.

The major challenges of bitcoins are it’s acceptance of online end-users because it is only known by small online merchants. Data are volatile any damage in the system then data is quickly lost. As we know that cryptocurrency is future digital currencies which are going to lead all financial transactions, as it opposes the centralized banking system. Blockchain which acts public financial transactions database.

## Bitcoin Transaction Lifecycle

In a bitcoin transaction, a value between bitcoin wallets are transferred and it gets included in the blockchain. Bitcoin is permission-less and you don’t need to set up an account for bitcoin transactions. The bitcoin address is used for a transaction this makes it transparent with hiding the identity of the person. A bitcoin address mathematically corresponds to a public key based on ECDSA – the digital signature algorithm used in bitcoin. First, the wallet constructs transactions, sign it using senders private key and broadcast it to network. The private key is a secret piece of data which keeps the proof that they were coming from an owner wallet. The nodes in the network validate transactions based on existing Blockchain and propagate the transaction to the miners.  

Miners add the transactions to the next block to be mined and keep collecting transactions for a time limit and constructs a new block and try to add in existing blockchain through a cryptographic hash computation.The first block of blockchain is called genesis block.  Mining makes sure that no node has the power to gain control over the network.  (a block may contain more than 500 transactions on average, the average size of a block is around 1 MB). Once the mining is over the block is included in the existing Blockchain.

Digital currency is also encrypted data which prevent the loss of data or ownership. A block in a blockchain consist of Header and List of transactions. The header of a block connects the transactions any change in the transaction will result in a change at the block header. The headers are connected in a chain and if you want to change anywhere in a block you will have to update the entire blockchain. Block Header consists of previous block hash, mining statistics used to construct block and Merkle tree root. Using the previous block hash makes the blockchain tamper-proof. The header consists of the mining statistics – timestamp, nonce, and difficulty. The hashing algorithm currently used in bitcoin is a SHA 256 algorithm.

##Creation, transaction, and Mining of Bitcoin

The number of bitcoins generated per block is set to decrease geometrically with 4 years. The theoretical limit for total bitcoins is slightly less than 21 million. Miners will get less reward as time progresses. The problem that arises during sending bitcoin is Double spending which happens when a person tries to send the same bitcoin for more than one transactions. This problem is solved by using a consensus algorithm, proof of work which is a computationally difficult hash generated by mining procedure. FORTH-like language is used for bitcoin scripting which is a stack-based language processed from left to right, The advantages of using this language are that we can avoid the loops so there won't be any halting problem present.

##Ethereum vs Hyperledger

After bitcoin being successful, there was rapid growth and investments in the Blockchain technology. But building blockchain applications has required a complex background in coding, cryptography, mathematics as well as significant resources till Vitalik Buterin publishes the Ethereum whitepaper. Ethereum is a permissionless, open software platform based on blockchain technology that enables developers to build and deploy decentralized applications. 

In the Ethereum blockchain, instead of mining for bitcoin, miners work to earn Ether, a type of crypto token that fuels the network. The rewards for miners are pre-written in a Smart Contract. A smart contract is a computer protocol intended to digitally facilitate, verify, or enforce the negotiation or performance of a contract. Smart contracts allow the performance of credible transactions without third parties. The term smart contract was coined by Nick Szabo.Blockchain can be a pioneering technology to realize smart contracts. The advantages of smart contracts are they are immutable,distributed,faster and cheaper. Some of the smart contract platforms are ethereum, hyperledger,rootstock, and ripple

Hyperledger is an open-source system software community which started in December 2019 by the Linux Foundation with the collaboration of global leaders like finance, banking, IoT, supply chain, manufacturing, and technologies. For building a trusting, accountable and transparent transaction hyperledger is developed. As though it is an open-source, collaboration system development which ensures transparency, longevity, interoperability, and support required to the blockchain technologies and to put forward it to the public and commercial mainstream. The main advantage of hyperledger is to increase transparency with low cost and increased dataflow with liquidity.

“ Hyperledger is an open-sourced community to benefit an ecosystem of hyperledger based solution providers and focused on blockchain-related uses that will work across a variety of industrial sectors”, a definition by the Executive director of hyperledger Brian Behlendorf.

It is a system that enables the developer all across the globe to develop a blockchain-based solution for their particular business application. In a hyperledger, all parties whose deal with transactions is directly connected to the network. Only the dealers know about the transaction details, ie, it provides confidentiality.

The peers are separated into two different runtimes in three distinct roles, they are endorser, committer, consenter. A committer will append validated transactions to their specific ledger. The endorser is responsible for simulating transaction and also preventing unstable and non-deterministic transactions. All endorser can act as a committer in the hyperledger network. The responsibilities of consenters are acting as a bodyguard which provides security to all transactions.

Hyperledger doesn’t have any cryptocurrency, but we can implement when required. It is having a permission network. The consensus algorithm is completely a new concept called Practical Byzantine Fault Tolerance(PBFT), it basically checks how much a transaction resides on a machine. It supports smart contracts written in chain code. The language used in hyperledger is Golang and Java.

Hyperledger makes every business industries to be unique and also it will make their application more personal and confidential. The main hyperledger projects are Hyperledger Fabric, which is used in market network and supply chains. Hyperledger Sawtooth is used for fishing, and Hyperledger Iroha and Indy used in blockchain-based mobile applications and databases in decentralized business networks

##Consensus Algorithms

The consensus is a procedure to reach in common agreement in a distributed platform to ensure correct operations in the presence of faulty individuals. This ensures that the next block in a blockchain is fully validated and secured. The Consensus algorithms that can be used in the permissionless environment are – Proof  of Work (PoW), Proof  of Stake (PoS) and Proof of Burn (PoB)

* Proof of Work (PoW) 👍 

The idea of PoW came from Dwork and Naor (1992), to combat junk emails. The emails are sent when you have done a considerable amount of work. This discourages the attacker from sending junk emails. The idea behind PoW is to do some work to mine a new block. It consumes resources like CPU, power and time. These kinds of algorithms are mainly used in permissionless blockchain. One of the major disadvantages of the PoW algorithm is that it consumes a lot of electricity. The miner must try different values to find nonce value. Once a node finds the nonce value it broadcasts the block into the network and other nodes must mutually confirm to validate the block after validation the new block is appended to the blockchain and the nod that mined the new block will get a reward PoW uses puzzle friendliness property of a cryptographic hash function as the work. Given x and y one should find the value of k such that Y = ( x || k ).

Bitcoin PoW uses Double SHA 256 Algorithm for hashing. Bitcoin PoW are very difficult to break but is possible with deploying high power servers to do more work than the total work of the blockchain.

* Proof of Stake(PoS) :

Proof of Stake was introduced to solve the huge energy loss problem caused the PoW. The miners should acquire sufficient stake to mine a new block. The major disadvantage in PoS system is that the richest node will dominate the network. Currently, the cryptocurrencies first use PoW as consensus algorithm and change later into PoS. PoS provides increased protection because for executing an attack the attacker will need a large amount of Bitcoin.

* Proof of Burn(PoB) :

The miners have to burn a certain amount of coins for mining a new block. Burning of coins means that some coins are transferred to a verifiable un-spendable address. Like PoW, PoB is also very expensive but in Pow real resources are lost but in PoB digital or virtual entity is lost. It is power efficient and burns coins mined using PoW.

* PAXOS Consensus Algorithm :

Paxos algorithm is mainly used in case of crash fault or network faults. PAXOS algorithms are used in permission blockchain. It is the first consensus Algorithm proposed by L. Lamport in 1989. PAXOS Consensus algorithm consists of a Proposer, Acceptor, and Listener. Proposer proposes a value for consensus and acceptor accepts the highest value proposed by the proposer and form a consensus. Each acceptor accepts a value from any of the proposers and notifies the learner the major voted value. Learn learns which value is chosen by the acceptor.

* Raft consensus algorithm :

The RAFT Consensus algorithm is also used in case of crash fault or network fault. It is mainly used in permissioned blockchain and is considered as an alternative for PAXOS. In RAFT consensus the nodes elect a leader and leader is responsible for state transition log replication across the followers. 

The leader candidate request for a vote by sending term, index to the nodes where the term is the last calculated hash known to the candidate + 1 and index is the latest committed transaction available to the candidate. Nodes compare the given values and decide whether to vote or decline. If two leader candidates send a request at the same time the leader with the highest term is elected by the nodes after verifying their request now the accepted leader sends a heartbeat message to the other one and he can follow the new leader.

Paxos and Raft can tolerate up to  n/2−1 number of crash faults but in case of a node acting malicious activities or  Byzantine Faults (including Crash or Network Failures),  e use Byzantine fault tolerance (BFT) or Practical Byzantine Fault Tolerance (PBFT) algorithms.

## Conclusion

Blockchain, the underlying technology of cryptocurrency, is seriously globalizing in today's world. It is useful to understand blockchains in the context of bitcoin, but we should not assume that all blockchain ecosystems need bitcoin mechanisms such as proof of work, longest chain rule,  Bitcoin is the first attempt at maintaining a decentralized, public ledger with no formal control or governance. There are significant challenges involved.
On the other hand, private distributed ledgers and blockchains can be deployed to solve other sets of problems. As ever, there are tradeoffs and pros and cons to each solution, and you need to consider these individually for each use case. Shortly, we expect to see some innovation in blockchains to improve performance and scalability, which is a special challenge for public blockchains. Along the same lines, there will be new consensus mechanisms going mainstream (such as proof-of-stake). For consensus and validation, blockchain researchers are investigating the efficient implementation of zero-knowledge proofs and specific variants such as zkSNARKs.

## Acknowledgements

The work described in the paper was done as a part of individual interests and for education purpose. The authors would like to thank Siju Koshy. Assistant professor Computer Science Department College of engineering Pathanapuram for his guidance throughout the work. 


## References

* A Next-Generation Smart Contract and Decentralized Application Platform, White paper on Etherium https://github.com/ethereum/wiki/wiki/WhitePaper 
* An Overview of Blockchain Technology:Architecture, Consensus, and Future Trends 2017 IEEE 6th International Congress on Big Data 
* Blockchain architecture and use cases - Course on Nptel 
* S. Nakamoto, Bitcoin: A peer-topeer electronic cash system, 2008. [Online]. Available: https://bitcoin.org/bitcoin.pdf
*  The proposal of PoS https://bitcointalk.org/index.php?topic=27787.0 
* F. Tschorsch and B. Scheuermann, Bitcoin and beyond: A technical survey on decentralized digital currencies, IEEE Communications Sur- veys Tutorials, vol. 18, no. 3, pp. 20842123, 2016. 
*  S. King and S. Nadal, Ppcoin: Peer-topeer crypto-currency with proof- of-stake,