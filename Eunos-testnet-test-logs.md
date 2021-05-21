Logs for Eunos testnet testings.

### Test status

- [X] ICX & Atomic swap
- [ ] New emission rate and foundation destruction
- [X] Oracle
- [ ] Burn tracking
- [ ] Lazy block reward calc and faster block sync, esp. on DEX rewards
- [ ] Merkle root change
- [ ] Chainsplit bug fix
- [ ] Difficulty adjustment
- [ ] Mainnet sync

## ICX and atomic swap

@monstrobishi

```
Seed/Hash generated: 829a2c735ce34675e79b930ab6169e199ec05e440f52165b879413b787803a15/b2fa8cca3f26ff7fa13910f451aba904dd545fb45c07fa55b9ad4673d63a8851
√ Completed: utxostoaccount
"c317ef924073cde0baf4d11b8f0feccf5792db1edf32e39c09a9b85765946db7"
√ Tx id: c317ef924073cde0baf4d11b8f0feccf5792db1edf32e39c09a9b85765946db7 confirmed
√ Completed: spv_getnewaddress
New SPV address generated: tb1qu3lshmncuyasyvre2u9zljw5yvl834kl6q0nhp
√ Completed: spv_getaddresspubkey
√ Completed: icx_createorder
"8d76991d61eb4c5c165291733b494c32156c9434909108732c8b304ce99f21d9"
√ Tx id: 8d76991d61eb4c5c165291733b494c32156c9434909108732c8b304ce99f21d9 confirmed
√ Completed: getnewaddress
New address generated: tpFdjDkwLRgSFXuZ91oWaHkV2eHoHR2byW
√ Completed: utxostoaccount
"52c14801c5469e3e1a5ae25d6343fb35c01a64700d1259b99739b2bf7edb66c9"
√ Tx id: 52c14801c5469e3e1a5ae25d6343fb35c01a64700d1259b99739b2bf7edb66c9 confirmed
√ Completed: getaddressinfo
√ Completed: icx_makeoffer
"f22fbc3130e7abf9c2cfdf77363b54f02d1458cc834eb21ec268e08bc90864ae"
√ Tx id: f22fbc3130e7abf9c2cfdf77363b54f02d1458cc834eb21ec268e08bc90864ae confirmed
√ Completed: icx_submitdfchtlc
"b2ea442ce5efeb552b19d5fc8ed201a423ad045774c71aaeb41577dbb6bccdfa"
√ Tx id: b2ea442ce5efeb552b19d5fc8ed201a423ad045774c71aaeb41577dbb6bccdfa confirmed
√ Completed: spv_getaddresspubkey
spvReceiverPubKey: 033bd0838f29138a36e4ba489af0cbca9b77c4afb410e504bde3ccf67112b44679
spvSenderPubKey: 03d02411b064afaf5b908b17f72da679473b26438683316cbf2c94f969b192228c
√ Completed: spv_syncstatus
√ Completed: spv_createhtlc
√ SPV tx submitted
SPV HTLC info: {"address":"2N1y4qknNeWGd8A5qSARj8aTSxkfapLmQjE","redeemScript":"63a820b2fa8cca3f26ff7fa13910f451aba904dd545fb45c07fa55b9ad4673d63a88518821033bd0838f29138a36e4ba489af0cbca9b77c4afb410e504bde3ccf67112b44679675fb2752103d02411b064afaf5b908b17f72da679473b26438683316cbf2c94f969b192228c68ac"}
√ Completed: spv_syncstatus
√ SPV tx submitted
√ Completed: spv_listhtlcoutputs
SPV HTLC outputs: {
  "result": [
    {
      "txid": "9ddcaa2d0be4dfec7e0ec91c2ae6e6308d0600cc7be8c7a674d472e6bd84d09b",
      "vout": 0,
      "amount": 0.00002,
      "address": "2N1y4qknNeWGd8A5qSARj8aTSxkfapLmQjE",
      "confirms": 0
    }
  ],
  "error": null,
  "id": "rpctest"
}
√ Completed: icx_submitexthtlc
"8b17516e0df8c4e1046df74150e531df45f5d8c0c55983f84ec7934c882fe509"
√ Tx id: 8b17516e0df8c4e1046df74150e531df45f5d8c0c55983f84ec7934c882fe509 confirmed
√ Completed: icx_listhtlcs
HTLC list: {
  "WARNING": "ICX and Atomic Swap are experimental features. You might end up losing your funds. USE IT AT YOUR OWN RISK.",
  "b2ea442ce5efeb552b19d5fc8ed201a423ad045774c71aaeb41577dbb6bccdfa": {
    "type": "DFC",
    "status": "OPEN",
    "offerTx": "f22fbc3130e7abf9c2cfdf77363b54f02d1458cc834eb21ec268e08bc90864ae",
    "amount": 10,
    "amountInEXTAsset": 1,
    "hash": "b2fa8cca3f26ff7fa13910f451aba904dd545fb45c07fa55b9ad4673d63a8851",
    "timeout": 500,
    "height": 429662,
    "refundHeight": 430162
  },
  "8b17516e0df8c4e1046df74150e531df45f5d8c0c55983f84ec7934c882fe509": {
    "type": "EXTERNAL",
    "status": "OPEN",
    "offerTx": "f22fbc3130e7abf9c2cfdf77363b54f02d1458cc834eb21ec268e08bc90864ae",
    "amount": 1,
    "amountInDFCAsset": 10,
    "hash": "b2fa8cca3f26ff7fa13910f451aba904dd545fb45c07fa55b9ad4673d63a8851",
    "htlcScriptAddress": "2N1y4qknNeWGd8A5qSARj8aTSxkfapLmQjE",
    "ownerPubkey": "033bd0838f29138a36e4ba489af0cbca9b77c4afb410e504bde3ccf67112b44679",
    "timeout": 15,
    "height": 429664
  }
}
√ Completed: spv_syncstatus
√ Completed: spv_syncstatus
√ SPV tx submitted
√ Completed: spv_syncstatus
√ Completed: spv_claimhtlc
√ SPV tx submitted
√ Completed: spv_gethtlcseed
Seed retrieved: "829a2c735ce34675e79b930ab6169e199ec05e440f52165b879413b787803a15"
√ Completed: icx_claimdfchtlc
"8a05b1b4d544b47e7d4ac3c4129f1eac6123711997fff28f96f4db17da79eecf"
√ Tx id: 8a05b1b4d544b47e7d4ac3c4129f1eac6123711997fff28f96f4db17da79eecf confirmed
```


## New emission rate and foundation destruction
## Oracle

@monstrobishi

```
√ Completed: appointoracle (weight 1)
√ Tx id: fbe2466b51bf1128f839ee662ea6aae3547bde9c8d2dda103946e8c91f65da2f confirmed
√ Completed: setoracledata
√ Tx id: fa771c7bdfe8b728b7e5c4f7c3ee2fe577f187f75d690909cbfb314a1de2f193 confirmed
√ Completed: getoracledata
Oracle data: {"weightage":1,"oracleid":"fbe2466b51bf1128f839ee662ea6aae3547bde9c8d2dda103946e8c91f65da2f","address":"76a914ad1eaafdd6edcf2260f28cb31e24117c240681ca88ac","priceFeeds":[{"token":"TESLA","currency":"EUR"},{"token":"TESLA","currency":"USD"}],"tokenPrices":[{"token":"TESLA","currency":"USD","amount":0.5,"timestamp":1621520613682}]}
TESLA Price (Should see 0.5): 0.5
√ Completed: setoracledata
√ Tx id: 3832e155938ca1afd3330d1640911f47161c6b0551320a41b2fd3911424089e9 confirmed
√ Completed: getoracledata
Oracle data: {"weightage":1,"oracleid":"fbe2466b51bf1128f839ee662ea6aae3547bde9c8d2dda103946e8c91f65da2f","address":"76a914ad1eaafdd6edcf2260f28cb31e24117c240681ca88ac","priceFeeds":[{"token":"TESLA","currency":"EUR"},{"token":"TESLA","currency":"USD"}],"tokenPrices":[{"token":"TESLA","currency":"USD","amount":1,"timestamp":1621520715217}]}
TESLA Price (Should see 1.0): 1
```

```
# No price feeds
defi-cli listprices
[
  {
    "token": "TESLA",
    "currency": "EUR",
    "ok": "no live oracles for specified request"
  },
  {
    "token": "TESLA",
    "currency": "USD",
    "ok": "no live oracles for specified request"
  }
]

√ Completed: appointoracle (weight 1)
√ Tx id: d1248472d78681257637f6cafb6eab9b89f4a64eb8c425208b52258994351d06 confirmed
√ Completed: appointoracle (weight 2)
√ Tx id: 96e02d6b4c3fbd7e5e98a56406689ae90e1eaf747031d6331126527ce9da91dc confirmed
√ Completed: setoracledata ({"currency":"USD", "tokenAmount":"1@TESLA"})
√ Tx id: f43960948fbb3b3e20d8f2b8356d4977a85f85d269f96b2e947ced71503eef87 confirmed
√ Completed: setoracledata ({"currency":"USD", "tokenAmount":"5@TESLA"})
√ Tx id: d8d1a75e0b1dc2e1c3cdb0dcdd43d7f5eb1e9882f65e6bb7577193a785ed7a1a confirmed
√ Completed: listlatestrawprices
{"result":[{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"d1248472d78681257637f6cafb6eab9b89f4a64eb8c425208b52258994351d06","weightage":1,"timestamp":1621567932,"rawprice":1,"state":"live"},{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"fbe2466b51bf1128f839ee662ea6aae3547bde9c8d2dda103946e8c91f65da2f","weightage":1,"timestamp":1621520715217,"rawprice":1,"state":"expired"},{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"f36a9f109f61df195a62ada0366a61051bd5c2f3a843e1e30332a0931bef2891","weightage":2,"timestamp":1621566101157,"rawprice":5,"state":"expired"},{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"8b2b86fb40f1501bdb88d025ede6fea8a715d90af7ed0ee41fe76ec217409fb4","weightage":1,"timestamp":1621565987540,"rawprice":1,"state":"expired"},{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"307ad68bcc4a02a8151917d2a57026fe75856474f77e1008896ca31bdfc352d9","weightage":1,"timestamp":1621516112916,"rawprice":1,"state":"expired"},{"priceFeeds":{"token":"TESLA","currency":"USD"},"oracleid":"96e02d6b4c3fbd7e5e98a56406689ae90e1eaf747031d6331126527ce9da91dc","weightage":2,"timestamp":1621568026,"rawprice":5,"state":"live"}],"error":null,"id":"rpctest"}

√ Completed: getprice
{"result":3.66666666,"error":null,"id":"rpctest"}

Price should be: ((1*1(weight))+(5*2(weight)))/3 = 3.66666666

√ Completed: listprices
{"result":[{"token":"TESLA","currency":"EUR","ok":"no live oracles for specified request"},{"token":"TESLA","currency":"USD","price":3.66666666,"ok":true}],"error":null,"id":"rpctest"}
```

```
√ Completed: updateoracle
√ Tx id: fc3f29d75b9e19e01f550e419651632193e5a90fc94c732c731ea7ec316255be confirmed
√ Completed: removeoracle
√ Tx id: d2836ce3b40375f7135c9514368421d5c58009439d150e6322e1ed504ef62236 confirmed
```

## Burn tracking

./src/defi-cli getburninfo
{
  "address": "7DefichainBurnAddressXXXXXXXdMUE5n",
  "amount": 10.00000000,
  "tokens": [
    "100.00000000@DDD#179"
  ],
  "feeburn": 8050.00000000
}

./src/defi-cli listcommunitybalances
{
  "AnchorReward": 8392.60537600,
  "IncentiveFunding": 3433505.56262100,
  "Burnt": 429501.90475200
}

## Lazy block reward calc and faster block sync
## Merkle root change
## Chainsplit bug fix
## Difficulty adjustment