# XKN Ledger: A Peer-to-Peer Electronic Cash System

## Introduction
The XKN Ledger is a slightly different take on Satoshi's brilliant Bitcoin white paper, sharing the same principles and ideology as BTC: a decentralized Peer-to-Peer cash system; but running on a state-of-the-art consensus algorithm that allows for near instant transaction settlement time. The project is meant to be completely decentralized in its development and on-chain governance, with no ICO fund raising or pre-mined coins.



## XKN Ledger Characteristics
I want to make the XKN Ledger as familiar as possible, maintaining most of the characteristics found on the Bitcoin network, those being:

Maximum Supply of 21,000,000 XKN;

Block Reward halves every four years (starting from ~50 XKN per 10 minutes);

XKN is the one and only token on the XKN Ledger, having 8 decimal places;



The main differences are:

Delegated Byzantine Fault Tolerant consensus algorithm;

5 seconds block time;

One block finality, meaning that transactions are considered confirmed and irreversible once they are put into a block;

Optional transaction fees; 1024 zero-fee transactions are allowed per block, but adding a transaction fee would make it higher priority;

Some degree of transaction scripting with Smart Contracts, enabling Multi-Signature Addresses and other interesting logics.



## Consensus Algorithm
Like all distributed systems, blockchain systems are challenged with network latency, transmission errors, software bugs, security loopholes and black-hat hacker threats. Moreover, its decentralized nature suggests that no participant of the system cannot be trusted. Malicious nodes may emerge, so does data difference due to conflicting interests.

To counter these potential errors, a blockchain system is in need of an efficient consensus mechanism to ensure that every node has a copy of a recognized version of the total ledger. Traditional fault tolerance mechanisms concerning certain problems may not be completely capable of tackling the issue that distributed and blockchain systems are faced with. A universal cure-to-all fault tolerance solution is in need.

Proof-of-Work mechanism, employed by the Bitcoin, addresses this issue rather brilliantly. But it comes with an obvious price, i.e. significant electricity cost and long transaction times. Further, with Bitcoin’s existence, new blockchains must find different hashing algorithms, so as to prevent computational attacks from it. For example, Litecoin adopts SCRYPT, rather than Bitcoin’s SHA256.

Byzantine Fault Tolerance mechanism is a universal solution for distributed systems. XKN Ledger proposes dBFT 2.0 (Delegated Byzantine Fault Tolerance) consensus algorithm based on PBFT (Practical Byzantine Fault Tolerance) algorithm, also used by Neo blockchain. The algorithm determines validator set according to real-time blockchain voting, which effectively enhances the effectiveness of the algorithm, bringing block time and transaction confirmation time savings with a 3-stage consensus as well as a recovery mechanism.



Read more about the XKN Ledger consensus algorithm at http://xknl.org/consensus-mechanism/



## Election Mechanism
Anyone can apply as a Validator Candidate by paying an entry fee to the network and a decentralized election mechanism defines the next set of Consensus Nodes, in real time.

Consensus Nodes have the power to decide on the network transaction fees, maximum transaction per block and other variables. However, they can not change the election rules or the Validator Candidate entry fee for example.

Anyone can vote into a specific or set of Validator Candidates of their choice by allocating XKN to them, the vote weight being proportional to the amount of XKNs in the voter’s wallet. Funds never leaves your wallet when you vote, but spending the XKNs used to vote with removes your vote on the Validator Candidates by a proportional amount of XKNs being spent.

The election mechanism runs in real time, per block, assuring that the list of Consensus Nodes is always changing based on the network choice. This guarantee competitiveness among Consensus Nodes to provide the best user experience possible and punishes the ones with bad reputation.



## Standby Nodes
Standby Nodes are a defined fixed set of Validator nodes to kick start the XKN Ledger and are needed to maintain a consistent block time from genesis block. Standby nodes are susceptible to the same Election Mechanism that other Validator nodes are, so they can be voted on to stay contributing to network consensus or voted out of the Validator node list if the XKN users choses so.

I will be running some Standby Nodes at the start of the blockchain but I expected to pull out once we get enough network maturity w.r.t. Validator nodes run by the community.

In addition, a few contributors will get the right to be a Standby Node based on either their technical contribution on GitHub or by donating to the project. Top 5 donors will be picked to run a Standby Node.

Proof-of-Work vs dBFT 2.0
I'm aware that we're exchanging some of the on-chain decentralization in order to achieve these ultra fast transaction settlement times. However, decentralization compromise might be smaller than you think.

**Proof of Work:**

In current PoW, anonymous people contribute with their hashing power to a Mining Pool in order to create new blocks and maintain the network. What very few people understand is that the block template is generated by the mining pool itself, and the miners just provides their hashing power to them.

In that sense, the blockchain consensus is mainly maintained by the largest mining pools. If a Pool acts in disagreement with what the miners want, they switch their hashing power to a more suitable Mining Pool and the bad ones fades away if they don't change their behavior.

**dBFT 2.0:**

In the XKN Ledger, instead of mining pools we have a set of Validator Nodes. These nodes are responsible to maintain the network by following the dBFT algorithm rules. This set of Validators Nodes are defined by the XKN community as they vote for which Validator(s) they want to keep on the network.

Naturally, Validators Nodes with bad reputation, such as failing to create blocks for a period of time, will be "down voted" by the XKN holders and will lose their right to create new blocks.

## XKN Ledger Development
I am the only one working the XKN Ledger development for the time being, the code is practically done but lacks community feedback and testing on a real world testnet environment. The source code can be found at the Krona-Project GitHub page: https://github.com/krona-project/krona (released today, Feb 15 2021).

I don't expect any money in return by developing/releasing this project and I'm doing it from pure passion. Once we have a fair amount of blockchain developers in our community, would be reasonable to implement a fund raising based development like the one in Bitcoin and Monero for example.

My goal is to be as decentralized and community driven as possible in regards to the XKN Ledger development, meaning every change would require community review and approval. In fact, any technical input from the community will be highly appreciated.

If you are a blockchain developer and want to contribute with the project, head to our GitHub page.

If you want to contribute with the project monetarily, you can donate to the BTC or ETH addresses below. Keep in mind that your donation is not needed to fund this project as I will continue to develop the XKN Ledger with or without donations.

Donate BTC: 3NK8U2NwrJd8BSSvsuF2pYYM3eYELBnNbJ

Donate ETH: 0x8A27d371Eb6e28a7725033E3814274F7816786fA



## Mainnet Launch
To be honest, we have some work to do prior to a mainnet launch. I expect to the XKN Ledger to be fully functional and running by the end of 2021, but the timeframe can change based on developers engagement and how the testnet network goes.

In addition, I'm expecting some feedbacks in regards to XKN Ledger technical, economics and other aspects of this project. I am completely open to any discussion and I'm willing to consider any change request, if they have a solid fundamental basis and community approval.



## Links
XKN Ledger website: https://xknl.org
GitHub: https://github.com/krona-project/krona
Reddit: https://reddit.com/r/XKNLedger
Twitter: https://twitter.com/XKNLedger