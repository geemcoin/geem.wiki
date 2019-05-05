Starting block **Version 4**, adaptive & difficulty driven minimum transaction fee is introduced. Its purpose is to stay at about the same level in fiat equivalent independently of the currency price. It varies depending on difficulty, therefore, services need to get the current minimum fee from the node when sending transactions.

Minimum tx fee is provided in responses from `geemd` or `walletd` in atomic units and **it is suggested not to use received value 'as is', but to round it up to one of two first digits after leading zeroes or double it** to make sure tx will not become invalid and stuck due to fee fluctuations. What do we mean by 'rounding up'?: Let's assume we have a current minimum fee as 0.00962411 GEEM in readable form. It is safer to send tx with fee 0.01 Geem or even 0.02000000 GEEM because minimum fee can change a little in next blocks, and may become higher which will render tx invalid if it doesn't get into the block by that time.

For services accepting payments in GEEM and finalizing transaction upon tx notification without network confirmations, it is recommended to at least check tx fee value against the current tx fee to see whether it has some margin.

**The maximum value for minimum tx fee is 0.01 GEEM or 1000000 atomic units.**

Until the hardfork at height 350000 old minimum fee is used.

### walletd

In walletd current minimal fee can be obtained from getStatus() JSON RPC method.

Output example:

```
{
  "id": "test",
  "jsonrpc": "2.0",
  "result": {
    "blockCount": 356721,
    "knownBlockCount": 356721,
    "lastBlockHash": "9ae2b3fd7351a84c775e3088869efcc8afe6424cc2bc0ba9bd448c542061099b",
    "minimalFee": 962411,
    "peerCount": 7
  }
}
```
### Node

To get the current fee from the **geemd** daemon, the HTTP RPC API `/getinfo` method can be used. In response there is `min_tx_fee` parameter which contains minimum tx fee in atomic units and human-readable fee can be found in parameter `readable_tx_fee`.

Output example:
```
{
    "alt_blocks_count": 0,
    "difficulty": 194860158,
    "fee_address": "G95DwiVGzrbPBAYZRaebH2Y5T5nwDvL4wRJo1xcrHynHAv7zqp39WGNaFCX6JeRyKk823aaF6bkN21MR62888rywVatVMGE",
    "grey_peerlist_size": 299,
    "height": 367010,
    "incoming_connections_count": 0,
    "last_known_block_index": 367009,
    "min_tx_fee": 962411,
    "outgoing_connections_count": 3,
    "readable_tx_fee": "0.00962411",
    "rpc_connections_count": 56,
    "start_time": 1556167833,
    "status": "OK",
    "top_block_hash": "9c731434fd331e4835bbe812e32981dd39c5c2065bff58b3d7cce9cf0ff630c1",
    "tx_count": 99999,
    "tx_pool_size": 8,
    "version": "2.4.2.000 (Kainaat)",
    "white_peerlist_size": 299
}
```
### GUI Wallets

In GUI wallets, minimum tx fee is rounded up and set automatically at 'normal' priority which is 2x minimum fee. Users can send transactions with low priority at their own risk.