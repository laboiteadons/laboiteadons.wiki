# About Ethereum
Ethereum is a public globally distributed and decentralized blockchain protocol.

An Ethereum network is comprised of computer nodes processing the exact same ledger of instructions in real time. It acts like a "World-Computer" capable of executing programmed "smart" contracts that cannot be tempered, cheated or destroyed.
Consensus about the "Truth" is reached through complex mathematics guaranteeing the immutability of the chain. Transactions are processed in blocks mined every 13 seconds (current average when writing this) by nodes. Miners are then rewarded by transactions fees. The currency for the fees is called Ether.

Ethereum is the most advanced and usable blockchain in the world.

[Learn more about blockchains and Ethereum](https://ethereum.org/)

## Why a Blockchain?
Ethereum brings by design many useful properties to a Donations platform.

_Decentralization_ means that the hashing power responsible for securing the "Truth", the ledger of everything that is or has been recorded the chain, is sufficiently distributed so that no individual nor organisation can take control of the history of the blockchain. The more decentralized the blockchain is, the more secure it gets.

_Immutability_ means that a transaction that has been recorded cannot be removed, guaranteeing the actual transfers of values and securing votes and instructions.
When opensourcing the smart contract, anyone can verify that the app is using the actual code, that its instructions are safe, and that no "dirty business" happens any time during usage. Because of that, there is no need to trust foreign actors in a transaction, as long as you trust the blockchain and the contract.
When you get a receipt for your transaction, it will always be valid and cannot be fake.

_Transparency_ means that any transaction can be verified freely by anyone browsing the ledger, with the value transfered and instructions data. Encrypted data never appears as clear on the chain.
When donating, you are sending funds to the app's smart contract. When browsing the blockchain, you can see that the smart contract redistributes the funds to the registered causes wallets. Then, you can continue to trace the funds until they reach a project's wallet or a contributor. You can control that the funds are moving correctly and are not diverted.

_High block frequency_ means that, when transactions happening in real time are processed and recorded to the chain in blocks, it happens fast enough so that it doesn't block real-life processes.
Sending funds to several wallets around the World is nearly instantenous. You will usually get the confirmation in a few seconds.

_Universality_ means that the Ethereum blockchain can be directly accessed by any application connected to the Internet, on any device, in many different programming languages, without censorship or network control. At its most basic, you only need to write down ten words on a piece of paper to have a wallet on the Ethereum blockchain.

## LaBoîteÀDons smart contract
The contract validates the distribution against a list of causes elected by the community ([read more in the Governance section](https://github.com/laboiteadons/laboiteadons/wiki/Organigr.am-Governance-(english))).
Then, if everything is valid, it processes every outgoing transactions one by one. The contract never stores funds itself.
On failure, funds are transferred back to the sender's wallet.