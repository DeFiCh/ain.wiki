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


# Vault functions

## Get a vault
```
./src/defi-cli getvault 7be4e7d41535874925c78fd3bee09247b7c8c0195048bfddd137dda4739e267d
{
  "vaultId": "7be4e7d41535874925c78fd3bee09247b7c8c0195048bfddd137dda4739e267d",
  "loanSchemeId": "1205",
  "ownerAddress": "2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a",
  "isUnderLiquidation": false,
  "collateralAmounts": [
  ],
  "loanAmount": [
  ],
  "collateralValue": 0.00000000,
  "loanValue": 0.00000000,
  "currentRatio": -1
}
```

## Update a vault

Update a vault to address `2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a` and loan scheme `LOAN1305`

```
./src/defi-cli updatevault 1268e5693e20e0cad7b1b6cf0b9cc30b94fdf78777a8d1f2378885dc1c58abc7 '{"ownerAddress":"2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a", "loanSchemeId":"LOAN1305"}'

3902fc1523f5874938dabb09cf4009f487510ee455b1f9b12a63bf6ffbe08600
```

## List vaults

Use `listvaults` to get all vaults owned by address `2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a`
```
./src/defi-cli listvaults '{"ownerAddress":"2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a"}'

[
  {
    "vaultId": "1268e5693e20e0cad7b1b6cf0b9cc30b94fdf78777a8d1f2378885dc1c58abc7",
    "ownerAddress": "2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a",
    "loanSchemeId": "LOAN1305",
    "isUnderLiquidation": false
  }
]
```

## Close vault

### Prerequisites

- Any DFI address to receive collaterals (if any) and half of creation fee back (other half is burnt).

Close vault `1268e5693e20e0cad7b1b6cf0b9cc30b94fdf78777a8d1f2378885dc1c58abc7` and send back collaterals and half of creation fee to address `2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a`

```
./src/defi-cli closevault 1268e5693e20e0cad7b1b6cf0b9cc30b94fdf78777a8d1f2378885dc1c58abc7 2MyHGN8foDrjA4tEL3Xmu33LGdBx1KwqH6a

bc2576438b04ed077cf2fd6ab27e87c4a61947300c08b5504a5a6636935c5473
```