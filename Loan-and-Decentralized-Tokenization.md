# Warning: Loans are in testing phase and is an experimental feature.

Interacting with Defichain loans requires multiple steps. Please refer to the [pinkpaper](https://github.com/DeFiCh/pinkpaper/tree/main/loan) to understand the different concepts such as :
* Collateral requirements
* Liquidation
* Auctions

This tutorial will teach you how to create a vault, take and payback a loan, and bid on an auction through the command line interface.

## Create a vault

### Prerequisites

- Any DFI address
- 2 DFI for vault creation

Create a vault for address `tajkVepLNNZYhKkdCt9TqRijYiZC96c8Gf` and loan scheme `LOAN1205`
```
./defi-cli createvault tajkVepLNNZYhKkdCt9TqRijYiZC96c8Gf LOAN1205

e06e8bcaeec0e44bebc05fe59758036565d71d916fd6918d875a708c1c44ed39
```
