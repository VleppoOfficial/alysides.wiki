The Token Tags CC is a custom CryptoConditions contract made for the Alysides Custom Contract library.

Token Tags can be used on any chain where the [ac\_cc](https://docs.komodoplatform.com/basic-docs/antara/antara-setup/antara-customizations.html#ac-cc) parameter, and the [Tokens CC](https://docs.komodoplatform.com/basic-docs/antara/antara-api/tokens.html), are enabled.

# Table of Contents

*   [Table of Contents](#TokenTagsModule-TableofContents)
*   [Summary](#TokenTagsModule-Summary)
*   [Token Tags Module Flow](#TokenTagsModule-TokenTagsModuleFlow)
*   [Methods](#TokenTagsModule-Methods)
    *   [tokentagaddress](#TokenTagsModule-tokentagaddress)
        *   [Arguments](#TokenTagsModule-Arguments)
        *   [Response](#TokenTagsModule-Response)
            *   [📌 Examples](#TokenTagsModule-📌Examples)
    *   [tokentagcreate](#TokenTagsModule-tokentagcreate)
        *   [Arguments](#TokenTagsModule-Arguments.1)
        *   [Response](#TokenTagsModule-Response.1)
            *   [📌 Examples](#TokenTagsModule-📌Examples.1)
    *   [tokentaghistory](#TokenTagsModule-tokentaghistory)
        *   [Arguments](#TokenTagsModule-Arguments.2)
        *   [Response](#TokenTagsModule-Response.2)
            *   [📌 Examples](#TokenTagsModule-📌Examples.2)
    *   [tokentaginfo](#TokenTagsModule-tokentaginfo)
        *   [Arguments](#TokenTagsModule-Arguments.3)
        *   [Response](#TokenTagsModule-Response.3)
            *   [📌 Examples](#TokenTagsModule-📌Examples.3)
    *   [tokentaglist](#TokenTagsModule-tokentaglist)
        *   [Arguments](#TokenTagsModule-Arguments.4)
        *   [Response](#TokenTagsModule-Response.4)
            *   [📌 Examples](#TokenTagsModule-📌Examples.4)
    *   [tokentagupdate](#TokenTagsModule-tokentagupdate)
        *   [Arguments](#TokenTagsModule-Arguments.5)
        *   [Response](#TokenTagsModule-Response.5)
            *   [📌 Examples](#TokenTagsModule-📌Examples.5)

# Summary

The Token Tags CC allows to attach amendable linked list data sets (“tags”) to any valid token created by the Tokens CC.

The module can be used as a means to add information about the token by its owners, and/or allowing token data to be amended over time.

To create a token tag, 100% of the token supply must be owned by the transaction creator.

# Token Tags CC Flow

*   Use [tokentagcreate](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685192/Token+Tags+Module#tokentagcreate) to create a token tag for the specified token
    
    *   The resulting transaction id is called `tokentagtxid` and it is used as a reference for further updates
        
*   Use [tokentagupdate](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685192/Token+Tags+Module#tokentagupdate) to update the specified token tag, as long as enough tokens are owned
    
*   The [tokentaghistory](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685192/Token+Tags+Module#tokentaghistory) method allow to discover all updates of a specified token tag ID.
    
*   The [tokentaginfo](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685192/Token+Tags+Module#tokentaginfo) method reveals public information for any or all available token tags.
    
*   The [tokentaglist](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685192/Token+Tags+Module#tokentaglist) method reveals a full list of all available token tags for the specified token ID.
    

# Methods

## tokentagaddress

**tokentagaddress (pubkey)**

The `tokentagaddress` method returns information about a Token Tags address according to a specific `pubkey`.

If no `pubkey` is provided, the `pubkey` used to launch the daemon is the default.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| pubkey | (string, optional) | the pubkey of the desired address |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| result | (string) | whether the command executed successfully |
| "GlobalPk Token Tags CC Address" | (string) | taking the Token Tags EVAL code as a modifier, this is the public address that corresponds to the tokentag contract's privkey, also known as Token Tags CC's global address |
| "mypk Token Tags CC Address" | (string) | taking the Token Tags EVAL code as a modifier, this is the Token Tags Antara address from the pubkey of the user |
| "mypk Normal Address" | (string) | the normal public address of the pubkey used to launch the chain |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentagaddress
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "success",
  "GlobalPk TokenTags CC Address": "REKWgQbkVyC9ByuDZRjLxSwj35nYMdhw5a",
  "GlobalPk TokenTags CC Balance": 0.00000000,
  "GlobalPk TokenTags Normal Address": "RALqE4FF2282oTzr2fRp6FzeREsxajpyU4",
  "GlobalPk TokenTags Normal Balance": 0.00000000,
  "GlobalPk TokenTags/Tokens CC Address": "RATTd6XNVkoi95n9yHMsY8e7mSdaotv6WX",
  "mypk TokenTags CC Address": "RVwb14ynkrbb7deiShHq4WZ8veW4iCqDUN",
  "mypk TokenTags CC Balance": 0.00000000,
  "mypk Normal Address": "RGN1wAJ8fJhfYAjjQ7wTLq3nUTkRewYJSv",
  "mypk Normal Balance": 960046.12835874
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentagaddress", "params":[]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "result": "success",
    "GlobalPk TokenTags CC Address": "REKWgQbkVyC9ByuDZRjLxSwj35nYMdhw5a",
    "GlobalPk TokenTags CC Balance": 0.00000000,
    "GlobalPk TokenTags Normal Address": "RALqE4FF2282oTzr2fRp6FzeREsxajpyU4",
    "GlobalPk TokenTags Normal Balance": 0.00000000,
    "GlobalPk TokenTags/Tokens CC Address": "RATTd6XNVkoi95n9yHMsY8e7mSdaotv6WX",
    "mypk TokenTags CC Address": "RVwb14ynkrbb7deiShHq4WZ8veW4iCqDUN",
    "mypk TokenTags CC Balance": 0.00000000,
    "mypk Normal Address": "RGN1wAJ8fJhfYAjjQ7wTLq3nUTkRewYJSv",
    "mypk Normal Balance": 960046.12835874
  },
  "error": null,
  "id": "curltest"
}
```

## tokentagcreate

**tokentagcreate tokenid tokensupply name updatesupply data (flags)**

The `tokentagcreate` method creates a new token tag for the specified `tokenid`.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`. This `txid` is the `tokentagid` that identifies the newly created token tag.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| tokenid | (string) | The ID of the token that the tag will be added to. |
| tokensupply | (number) | The maximum available supply of the token; this should be equal to the total number of `tokenid` tokens. |
| name | (string) | The name for the resulting token tag. |
| updatesupply | (number) | The amount of `tokenid` tokens that will be required to own in order to update this token tag. If the `TTF_ALLOWANYSUPPLY` flag is not set, this number must be more than 50% of the total supply of `tokenid` tokens. |
| data | (string) | A store of arbitrary data for the token tag creation. |
| flags | (number, optional) | A parameter that can enable/disable certain functionalities for the resulting token tag.<br><br>Multiple flags can be set by passing the sum of each selected flag as a single parameter. (e.g. if both flags 4 and 8 need to be set, it can be done by passing 12 to the flags parameter)<br><br>Below is a list of flags available for `tokentagcreate`:<br><br>**1** (`TTF_TAGCREATORONLY`) - Only the creator of this token tag will be allowed to update it.<br><br>**2** (`TTF_ALLOWANYSUPPLY`) - Allows `updatesupply` for this token tag to be set to below 51% of the total token supply. By default, only values above 51% of the total token supply are allowed for `updatesupply`.<br><br>Note: depending on the `updatesupply` value set, this flag may allow multiple parties that own this token to post update transactions to this tag at the same time. Use with caution.<br><br>**4** (`TTF_CONSTREQS`) - Disables changing the token tag's `updatesupply` from what was initially set in the tag's creation transaction.<br><br>**8** (`TTF_NOESCROWUPDATES`) - Disables escrow update functionality for this token tag. Currently, this flag has no effect since escrow update functionality is not done yet.<br><br>**16** (`TTF_AWAITNOTARIES`) - Requires the resulting token tag and any of its latest updates to be notarized at least once (or confirmed at least 100 times) before allowing the token tag to be updated further. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type” | (string) | the type of offer that will be broadcasted. For `tokentagcreate`, the type will always be `"tag_create"` |
| “name“ | (string) | the recorded name of the token tag |
| “data“ | (string) | the recorded arbitrary data store of the token tag |
| “signing\_key“ | (string) | the pubkey that created and signed this transaction |
| “tokenid“ | (string) | the recorded token that the tag will be attached to |
| “required\_update\_supply“ | (number) | the recorded amount of `tokenid` tokens that will be required to own in order to update this token tag |
| “tag\_creator\_updates\_only“ | (bool) | whether or not the token tag will prohibit anyone except the creator pubkey to update it further. If the `TTF_TAGCREATORONLY` flag is set, will be `false`, otherwise is set to `true`. |
| “any\_update\_supply\_enabled“ | (bool) | whether or not the token tag will allow any `updatesupply` value (as long as it is not 0 and does not exceed max token supply) to be specified for this tag and future updates. If the `TTF_ALLOWANYSUPPLY` flag is set, will be `true`, otherwise is set to `false`. |
| “fixed\_update\_requirements“ | (bool) | whether or not the token tag will allow changing the `updatesupply` value in future updates from the value set in the initial tag creation transaction. If the `TTF_CONSTREQS` flag is set, will be `true`, otherwise is set to `false`. |
| “escrow\_updates\_enabled“ | (bool) | whether or not the token tag will prohibit escrow type update transactions. If the `TTF_NOESCROWUPDATES` flag is set, will be `false`, otherwise is set to `true`. |
| “notarisation\_required“ | (bool) | whether the resulting token tag and any latest updates must be notarized before adding further updates is allowed. If the `TTF_AWAITNOTARIES` flag is set, will be `true`, otherwise is set to `false`. |
| “flags“ | (number) | the recorded flag value |
| “result“ | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentagcreate d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec 10 "TokenTag1" 6 "TokenTagData" 0
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f89026e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2928140b0308656c19f5b192bdd873207a75175526a752c1e1ef77c0824cbc7de99cfd837a2c5a10c3dc9e2999c80d11e31ffbe7ff7204df64801b7c72badcf5650acf4a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000048473044022028ef79f3f84a5f4f0fa57b803fbc11d8425bf95c4b669428870567f79bdc85a80220229b8cc9749fbfb99f8317940e43837ab78e782a8b00ada45bd97d49fd7403e501ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275d0faf20500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000946a4c91f57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec6da963012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ec82a7e3fc701d87b7448d43971dae09b9ff282c3a2ba1739488cc3cd88d7ed80a0000000000000006000000000000000009546f6b656e546167310c546f6b656e5461674461746100000000ac0100000000000000000000000000",
  "type": "tag_create",
  "name": "TokenTag1",
  "data": "TokenTagData",
  "signing_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
  "required_update_supply": 6,
  "tag_creator_updates_only": "false",
  "any_update_supply_enabled": "false",
  "fixed_update_requirements": "false",
  "escrow_updates_enabled": "true",
  "notarisation_required": "false",
  "flags": 0,
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentagcreate", "params":["d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec", "10", "TokenTag1", "6", "TokenTagData", "0"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f89026e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2928140b0308656c19f5b192bdd873207a75175526a752c1e1ef77c0824cbc7de99cfd837a2c5a10c3dc9e2999c80d11e31ffbe7ff7204df64801b7c72badcf5650acf4a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000048473044022028ef79f3f84a5f4f0fa57b803fbc11d8425bf95c4b669428870567f79bdc85a80220229b8cc9749fbfb99f8317940e43837ab78e782a8b00ada45bd97d49fd7403e501ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275d0faf20500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000946a4c91f57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec6da963012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ec82a7e3fc701d87b7448d43971dae09b9ff282c3a2ba1739488cc3cd88d7ed80a0000000000000006000000000000000009546f6b656e546167310c546f6b656e5461674461746100000000ac0100000000000000000000000000",
    "type": "tag_create",
    "name": "TokenTag1",
    "data": "TokenTagData",
    "signing_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
    "required_update_supply": 6,
    "tag_creator_updates_only": "false",
    "any_update_supply_enabled": "false",
    "fixed_update_requirements": "false",
    "escrow_updates_enabled": "true",
    "notarisation_required": "false",
    "flags": 0,
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f89026e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2928140b0308656c19f5b192bdd873207a75175526a752c1e1ef77c0824cbc7de99cfd837a2c5a10c3dc9e2999c80d11e31ffbe7ff7204df64801b7c72badcf5650acf4a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000048473044022028ef79f3f84a5f4f0fa57b803fbc11d8425bf95c4b669428870567f79bdc85a80220229b8cc9749fbfb99f8317940e43837ab78e782a8b00ada45bd97d49fd7403e501ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275d0faf20500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000946a4c91f57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec6da963012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ec82a7e3fc701d87b7448d43971dae09b9ff282c3a2ba1739488cc3cd88d7ed80a0000000000000006000000000000000009546f6b656e546167310c546f6b656e5461674461746100000000ac0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
b7bda2195b939869c2918fc5c2ced7c2f6ea642c892401db72148922e23654c4
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f89026e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2928140b0308656c19f5b192bdd873207a75175526a752c1e1ef77c0824cbc7de99cfd837a2c5a10c3dc9e2999c80d11e31ffbe7ff7204df64801b7c72badcf5650acf4a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000048473044022028ef79f3f84a5f4f0fa57b803fbc11d8425bf95c4b669428870567f79bdc85a80220229b8cc9749fbfb99f8317940e43837ab78e782a8b00ada45bd97d49fd7403e501ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275d0faf20500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000946a4c91f57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec6da963012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ec82a7e3fc701d87b7448d43971dae09b9ff282c3a2ba1739488cc3cd88d7ed80a0000000000000006000000000000000009546f6b656e546167310c546f6b656e5461674461746100000000ac0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "b7bda2195b939869c2918fc5c2ced7c2f6ea642c892401db72148922e23654c4",
  "error": null,
  "id": "curltest"
}
```

The returned string is the token tag creation `txid`, otherwise known as the `tokentagid`.

## tokentaghistory

**tokentaghistory tokentagid (samplenum reverse)**

The `tokentaghistory` method returns an array of update (including the initial creation) transaction IDs for the specified `tokentagid`. The size and sorting of the array can be configured using the `reverse` and `samplenum` parameters.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| tokentagid | (string) | the ID of the token tag to examine |
| samplenum | (number, optional) | maximum amount of update IDs to retrieve. If 0 or unspecified, returns all event IDs |
| reverse | (bool, optional) | Can be "true" or "false". If set to "true", sorts update IDs from latest to oldest, if set to "false", sorts update IDs from oldest to latest. Default is "false". |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| updatetxids | (array of strings) | transaction IDs of token tag updates |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentaghistory 30db896e04b934046b5a72c8fdc5bd74be2f20b794be3f6c9006a0175d102cc3
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
[
  "30db896e04b934046b5a72c8fdc5bd74be2f20b794be3f6c9006a0175d102cc3",
  "0c947b1eae12d695c9bfe0eea90f8e932b8763c1d687f78a4582c21681e211ee",
  "86e6e84fd502fe3c84ed0bd311737b8cb41881687853d234f21bf5daf93588ba",
  "be7637ffa8711ceaa4d0dab52035420968ce5631751828f9726621270f2b6573",
  "2762881e19ec4da9c47ecdfa5615c8c9c93b734e73e5e126994cd8fa3ee5c1db",
  "a66da44b87ff507a31f123e1f955c8f99d0e1b19eb73c848fddbbe4c11eae813"
]
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentaghistory", "params":["30db896e04b934046b5a72c8fdc5bd74be2f20b794be3f6c9006a0175d102cc3"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": [
    "30db896e04b934046b5a72c8fdc5bd74be2f20b794be3f6c9006a0175d102cc3",
    "0c947b1eae12d695c9bfe0eea90f8e932b8763c1d687f78a4582c21681e211ee",
    "86e6e84fd502fe3c84ed0bd311737b8cb41881687853d234f21bf5daf93588ba",
    "be7637ffa8711ceaa4d0dab52035420968ce5631751828f9726621270f2b6573",
    "2762881e19ec4da9c47ecdfa5615c8c9c93b734e73e5e126994cd8fa3ee5c1db",
    "a66da44b87ff507a31f123e1f955c8f99d0e1b19eb73c848fddbbe4c11eae813"
  ],
  "error": null,
  "id": "curltest"
}
```

## tokentaginfo

**tokentaginfo txid**

The `tokentaginfo` method returns information about any type of transaction created by the Token Tags Module.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| txid | (string) | ID of an Token Tags Module transaction. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| ”result” | (string) | whether the command executed successfully |
| ”txid” | (string) | ID of the transaction being examined |
| ”type” | (string) | the type of the transaction being examined. There are two types: creation (`tag_create`) and update (`tag_update`) |

The following information will be displayed based on the transaction type.

For creation transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “name“ | (string) | the name of the token tag |
| “creator\_pubkey“ | (string) | the pubkey that created and signed this transaction |
| “tokenid” | (string) | the token that the tag is attached to |
| “token\_full\_supply“ | (string) | the maximum available supply of the `tokenid` token |
| “initial\_data“ | (string) | the arbitrary data stored in the token tag creation transaction |
| “tag\_creator\_updates\_only” | (string) | whether or not the token tag will prohibit anyone except the creator pubkey to update it further. If the `TTF_TAGCREATORONLY` flag is set, will be `false`, otherwise is set to `true`. |
| “any\_update\_supply\_enabled“ | (string) | whether or not the token tag will allow any `updatesupply` value (as long as it is not 0 and does not exceed max token supply) to be specified for this tag and future updates. If the `TTF_ALLOWANYSUPPLY` flag is set, will be `true`, otherwise is set to `false`. |
| “fixed\_update\_requirements“ | (bool) | whether or not the token tag will allow changing the `updatesupply` value in future updates from the value set in the initial tag creation transaction. If the `TTF_CONSTREQS` flag is set, will be `true`, otherwise is set to `false`. |
| “escrow\_updates\_enabled“ | (number) | whether or not the token tag will prohibit escrow type update transactions. If the `TTF_NOESCROWUPDATES` flag is set, will be `false`, otherwise is set to `true`. |
| “notarisation\_required“ | (bool) | whether the resulting token tag and any latest updates must be notarized before adding further updates is allowed. If the `TTF_AWAITNOTARIES` flag is set, will be `true`, otherwise is set to `false`. |
| “flags“ | (bool) | the recorded flag value |
| “latest\_data“ | (number) | the arbitrary data stored in the latest update transaction of this token tag |
| “latest\_update” | (string) | the transaction ID of the latest update transaction of this token tag |
| “tokens\_required\_to\_update” | (string) | the amount of `tokenid` tokens currently needed to have in a pubkey in order for it to be able to sign an update transaction for this tag |

For update transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| ”token\_tag\_id” | (string) | ID of the token tag this update references |
| ”required\_update\_supply\_set” | (string) | the amount of `tokenid` tokens set by this update that is/was required to own in order to further update this token tag |
| ”data” | (string) | the arbitrary data of this token tag update |
| ”signing\_key” | (string) | the pubkey that created and signed this transaction |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentaginfo 15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "success",
  "txid": "15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b",
  "type": "tag_create",
  "name": "TokenTag2",
  "creator_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
  "token_full_supply": 10,
  "initial_data": "TokenTagData2",
  "tag_creator_updates_only": "true",
  "any_update_supply_enabled": "true",
  "fixed_update_requirements": "true",
  "escrow_updates_enabled": "true",
  "notarisation_required": "false",
  "flags": 7,
  "latest_data": "data2",
  "latest_update": "10e19c736b8491a289e276f9a589535e5f92a15b9d4a8262e4434b8498652704",
  "tokens_required_to_update": 4
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentaginfo", "params":["15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "result": "success",
    "txid": "15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b",
    "type": "tag_create",
    "name": "TokenTag2",
    "creator_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
    "token_full_supply": 10,
    "initial_data": "TokenTagData2",
    "tag_creator_updates_only": "true",
    "any_update_supply_enabled": "true",
    "fixed_update_requirements": "true",
    "escrow_updates_enabled": "true",
    "notarisation_required": "false",
    "flags": 7,
    "latest_data": "data2",
    "latest_update": "10e19c736b8491a289e276f9a589535e5f92a15b9d4a8262e4434b8498652704",
    "tokens_required_to_update": 4
  },
  "error": null,
  "id": "curltest"
}
```

## tokentaglist

**tokentaglist tokenid (pubkey)**

The `tokentaglist` method returns an array of every token tag creation ID in the blockchain related to the specified `tokenid` and the pubkey used to launch the daemon.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| pubkey | (string, optional) | If specified, token tag creation transaction IDs that do not contain the signature of the specified pubkey will be discarded from the returned list. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| tokentagids | (array of strings) | transaction IDs of token tag creations |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentaglist d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
[
  "42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5",
  "15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b",
  "b7bda2195b939869c2918fc5c2ced7c2f6ea642c892401db72148922e23654c4",
  "ede433a3db7767b78c9752b22df191dd03877446bd71f4f202ef980ccd6689d1"
]
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentaglist", "params":["d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": [
    "42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5",
    "15639fc3f781f06a0892da8f25a779c04fb49b072b9126844da9436bbd81784b",
    "b7bda2195b939869c2918fc5c2ced7c2f6ea642c892401db72148922e23654c4",
    "ede433a3db7767b78c9752b22df191dd03877446bd71f4f202ef980ccd6689d1"
  ],
  "error": null,
  "id": "curltest"
}
```

## tokentagupdate

**tokentagupdate tokentagid newupdatesupply data**

The `tokentagupdate` method creates a new update for the the specified `tokentagid`.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`. This `txid` is the update transaction ID that identifies the newly created update for the given token tag.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| tokentagid | (string) | The ID of the token tag that will be updated. |
| newupdatesupply | (number) | The amount of `tokenid` tokens that will be required to own in order to further update this token tag after this update is confirmed. If the `TTF_ALLOWANYSUPPLY` flag in the tag’s creation transaction is not set, this number must be more than 50% of the total supply of `tokenid` tokens. |
| data | (string) | A store of arbitrary data for the token tag update. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type“ | (string) | the type of offer that will be broadcasted. For `tokentagupdate`, the type will always be `"tag_update"` |
| “token\_tag\_id“ | (string) | the recorded token tag ID |
| “new\_required\_update\_supply“ | (number) | the recorded amount of `tokenid` tokens that will be required to own in order to further update this token tag |
| “previous\_required\_update\_supply“ | (number) | the previous amount of `tokenid` tokens that was required to own in order to update this token tag |
| “data“ | (string) | the recorded arbitrary data store of the token tag update |
| “signing\_key“ | (string) | the pubkey that created and signed this transaction |
| “tokenid“ | (string) | the recorded token that the tag is attached to |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD tokentagupdate 42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5 6 "DataUpdate"
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f89036e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da00000000a74ca5a281a1a0819ca28194a067a565802103aaa67714884b05ab2b8d424e7065a92a5c574405b33967715b0859fecae2d74b81404cca42b98284c873f4fe9e13011de4a82dd9260a8fc26a0ded7672a4d903cfc47e8007e0327460113a92eddfbc481982bc12b5975f271151f6ab5730660010eea129a5278020f10b3367bbd89825fa7075686f35e47940b322ff4858ee4115f02ea0d02eece58103020000af038001a9a10001ffffffff6e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29281407a3849e2f3b4aa74ecf7d8b2dc8de03cb0466c3984fbac943eb886b2a2dd7e5839e7b2e6b7876146d94e6cb1ea6032e16790c8b93c816272374dd98a56abb4f9a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000049483045022100b92c845b8f05e23a70f8ad9aa0eefcc4f13b2b26652f759fd2af72ebe7af09c402202c84866f3be03e03950afe379dbbb5a012789ad6841b356bb3020042ef24fbdd01ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275e021f30500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00000000000000007f6a4c7cf57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec58a975012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292d5acdb9283cfff0b2f3c46d49dc3aa51c78cd86663c65ebabf038a59829f914206000000000000000a4461746155706461746500000000ac0100000000000000000000000000",
  "type": "tag_update",
  "token_tag_id": "42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5",
  "new_required_update_supply": 6,
  "previous_required_update_supply": 6,
  "data": "DataUpdate",
  "signing_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"tokentagstopoffer", "params":["42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5", "6", "DataUpdate"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f89036e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da00000000a74ca5a281a1a0819ca28194a067a565802103aaa67714884b05ab2b8d424e7065a92a5c574405b33967715b0859fecae2d74b81404cca42b98284c873f4fe9e13011de4a82dd9260a8fc26a0ded7672a4d903cfc47e8007e0327460113a92eddfbc481982bc12b5975f271151f6ab5730660010eea129a5278020f10b3367bbd89825fa7075686f35e47940b322ff4858ee4115f02ea0d02eece58103020000af038001a9a10001ffffffff6e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29281407a3849e2f3b4aa74ecf7d8b2dc8de03cb0466c3984fbac943eb886b2a2dd7e5839e7b2e6b7876146d94e6cb1ea6032e16790c8b93c816272374dd98a56abb4f9a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000049483045022100b92c845b8f05e23a70f8ad9aa0eefcc4f13b2b26652f759fd2af72ebe7af09c402202c84866f3be03e03950afe379dbbb5a012789ad6841b356bb3020042ef24fbdd01ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275e021f30500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00000000000000007f6a4c7cf57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec58a975012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292d5acdb9283cfff0b2f3c46d49dc3aa51c78cd86663c65ebabf038a59829f914206000000000000000a4461746155706461746500000000ac0100000000000000000000000000",
    "type": "tag_update",
    "token_tag_id": "42919f82598a03bfba5ec66366d88cc751aac39dd4463c2f0bffcf8392dbacd5",
    "new_required_update_supply": 6,
    "previous_required_update_supply": 6,
    "data": "DataUpdate",
    "signing_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "tokenid": "d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec",
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f89036e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da00000000a74ca5a281a1a0819ca28194a067a565802103aaa67714884b05ab2b8d424e7065a92a5c574405b33967715b0859fecae2d74b81404cca42b98284c873f4fe9e13011de4a82dd9260a8fc26a0ded7672a4d903cfc47e8007e0327460113a92eddfbc481982bc12b5975f271151f6ab5730660010eea129a5278020f10b3367bbd89825fa7075686f35e47940b322ff4858ee4115f02ea0d02eece58103020000af038001a9a10001ffffffff6e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29281407a3849e2f3b4aa74ecf7d8b2dc8de03cb0466c3984fbac943eb886b2a2dd7e5839e7b2e6b7876146d94e6cb1ea6032e16790c8b93c816272374dd98a56abb4f9a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000049483045022100b92c845b8f05e23a70f8ad9aa0eefcc4f13b2b26652f759fd2af72ebe7af09c402202c84866f3be03e03950afe379dbbb5a012789ad6841b356bb3020042ef24fbdd01ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275e021f30500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00000000000000007f6a4c7cf57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec58a975012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292d5acdb9283cfff0b2f3c46d49dc3aa51c78cd86663c65ebabf038a59829f914206000000000000000a4461746155706461746500000000ac0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
a66da44b87ff507a31f123e1f955c8f99d0e1b19eb73c848fddbbe4c11eae813
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f89036e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da00000000a74ca5a281a1a0819ca28194a067a565802103aaa67714884b05ab2b8d424e7065a92a5c574405b33967715b0859fecae2d74b81404cca42b98284c873f4fe9e13011de4a82dd9260a8fc26a0ded7672a4d903cfc47e8007e0327460113a92eddfbc481982bc12b5975f271151f6ab5730660010eea129a5278020f10b3367bbd89825fa7075686f35e47940b322ff4858ee4115f02ea0d02eece58103020000af038001a9a10001ffffffff6e9468c8fee329b8a05753eb7a1dcc2f5de4c4af090445f4f839fdb37b78b6da010000007b4c79a276a072a26ba067a565802102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29281407a3849e2f3b4aa74ecf7d8b2dc8de03cb0466c3984fbac943eb886b2a2dd7e5839e7b2e6b7876146d94e6cb1ea6032e16790c8b93c816272374dd98a56abb4f9a100af038001f5a10001ffffffff13e8ea114cbedbfd48c873eb191b0e9df9c855f9e123f1317a50ff874ba46da60200000049483045022100b92c845b8f05e23a70f8ad9aa0eefcc4f13b2b26652f759fd2af72ebe7af09c402202c84866f3be03e03950afe379dbbb5a012789ad6841b356bb3020042ef24fbdd01ffffffff041027000000000000403e4da23ba00aa003800102af038001a9a12da22b8020019af84821321c1b04bace40c50e72938b2eeb00bc46c471e7298e4bb17c27cc810302080082020204cc0a00000000000000693e4da23ba00aa003800102af038001f5a12da22b8020909eba70f76dc9599f284d574e8ebd2971f17df7216d43bee77f169fe20ae2a5810302040082020204cc270402f501012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29275e021f30500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00000000000000007f6a4c7cf57401d87e8dd83ccc889473a12b3a2c28ffb909ae1d97438d44b7871d70fce3a782ec58a975012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292d5acdb9283cfff0b2f3c46d49dc3aa51c78cd86663c65ebabf038a59829f914206000000000000000a4461746155706461746500000000ac0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "a66da44b87ff507a31f123e1f955c8f99d0e1b19eb73c848fddbbe4c11eae813",
  "error": null,
  "id": "curltest"
}
```

The returned string is the update `txid` for the specified `tokentagid`.

* * *