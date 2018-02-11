Taurus is an open source peer-to-peer cryptocurrency. On top of Bitcoin's feature set, it currently offers instant transactions (InstantSend), private transactions (PrivateSend) and operates a self-governing and self-funding model that enables the Taurus network to pay individuals and businesses to perform work that adds value to the network. Taurus's decentralized governance and budgeting system makes it a decentralized autonomous organization (DAO).

The Taurus Core Team, responsible for developing the currency, has since grown to 10 full-time employees, 6 part-time employees, and some of unpaid volunteers. All Core Team employees are paid from Taurus's budget system and therefore are not reliant on donations or sponsorships that can lead to conflicts of interest.

# Masternodes
Unlike Bitcoin's single-tier network, where all jobs on the network are performed by miners, Taurus utilizes a two-tier network. Certain network functions, such as creating new blocks, are handled by the miners. The second tier of the Taurus network consists of "masternodes" which perform PrivateSend, InstantSend, and governance functions.

Masternodes require 1000 TAP as collateral to prevent sybil attacks. That collateral can be spent at any time, but doing so removes the associated masternode from the network. Because masternodes provide vital network functions, the block reward is split between miners and masternodes, with each group earning 45% of the block reward. The remaining 10% of each block reward funds the "budget" or "treasury" system.

# PrivateSend
PrivateSend is a coin-mixing service based on CoinJoin, with numerous modifications. These include using masternodes instead of a single website, chaining by mixing with multiple masternodes, restricting the mixing to only accept certain denominations (e.g.: 0.01 TAP, 0.1 TAP, 1 TAP, and 10 TAP, etc.), and passive mode. The maximum allowed for a PrivateSend transaction is 1000 TAP.

In its current implementation it adds privacy to transactions by combining identical inputs from multiple users into a single transaction with several outputs. Due to the identical inputs, transactions usually cannot be directly traced, obfuscating the flow of funds. PrivateSend makes Taurus "fungible" by mixing the coins in the same denomination with other wallets, ensuring that all coins are of the same value.

# InstantSend
InstantSend is a service that allows for near-instant transactions. Through this system, inputs can be locked to specific transactions and verified by consensus of the masternode network. Conflicting transactions and blocks are rejected. If a consensus cannot be reached, validation of the transaction occurs through standard block confirmation. InstantSend solves the double-spending problem without the longer confirmation times of other cryptocurriencies such as Bitcoin.
