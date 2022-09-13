The Agreements CC is a custom CryptoConditions contract made for the Komodo Custom Contract library.

Agreements can be created on any chain where the [ac\_cc](https://docs.komodoplatform.com/basic-docs/antara/antara-setup/antara-customizations.html#ac-cc) parameter is enabled.

# Table of Contents

*   [Table of Contents](#AgreementsModule-TableofContents)
*   [Summary](#AgreementsModule-Summary)
*   [Agreements Module Flow](#AgreementsModule-AgreementsModuleFlow)
*   [Methods](#AgreementsModule-Methods)
    *   [agreementaccept](#AgreementsModule-agreementaccept)
        *   [Arguments](#AgreementsModule-Arguments)
        *   [Response](#AgreementsModule-Response)
            *   [📌 Examples](#AgreementsModule-📌Examples)
    *   [agreementaddress](#AgreementsModule-agreementaddress)
        *   [Arguments](#AgreementsModule-Arguments.1)
        *   [Response](#AgreementsModule-Response.1)
            *   [📌 Examples](#AgreementsModule-📌Examples.1)
    *   [agreementamend](#AgreementsModule-agreementamend)
        *   [Arguments](#AgreementsModule-Arguments.2)
        *   [Response](#AgreementsModule-Response.2)
            *   [📌 Examples](#AgreementsModule-📌Examples.2)
    *   [agreementclose](#AgreementsModule-agreementclose)
        *   [Arguments](#AgreementsModule-Arguments.3)
        *   [Response](#AgreementsModule-Response.3)
            *   [📌 Examples](#AgreementsModule-📌Examples.3)
    *   [agreementcreate](#AgreementsModule-agreementcreate)
        *   [Arguments](#AgreementsModule-Arguments.4)
        *   [Response](#AgreementsModule-Response.4)
            *   [📌 Examples](#AgreementsModule-📌Examples.4)
    *   [agreementdispute](#AgreementsModule-agreementdispute)
        *   [Arguments](#AgreementsModule-Arguments.5)
        *   [Response](#AgreementsModule-Response.5)
            *   [📌 Examples](#AgreementsModule-📌Examples.5)
    *   [agreementeventlog](#AgreementsModule-agreementeventlog)
        *   [Arguments](#AgreementsModule-Arguments.6)
        *   [Response](#AgreementsModule-Response.6)
            *   [📌 Examples](#AgreementsModule-📌Examples.6)
    *   [agreementinfo](#AgreementsModule-agreementinfo)
        *   [Arguments](#AgreementsModule-Arguments.7)
        *   [Response](#AgreementsModule-Response.7)
            *   [📌 Examples](#AgreementsModule-📌Examples.7)
    *   [agreementinventory](#AgreementsModule-agreementinventory)
        *   [Arguments](#AgreementsModule-Arguments.8)
        *   [Response](#AgreementsModule-Response.8)
            *   [📌 Examples](#AgreementsModule-📌Examples.8)
    *   [agreementlist](#AgreementsModule-agreementlist)
        *   [Arguments](#AgreementsModule-Arguments.9)
        *   [Response](#AgreementsModule-Response.9)
            *   [📌 Examples](#AgreementsModule-📌Examples.9)
    *   [agreementreferences](#AgreementsModule-agreementreferences)
        *   [Arguments](#AgreementsModule-Arguments.10)
        *   [Response](#AgreementsModule-Response.10)
            *   [📌 Examples](#AgreementsModule-📌Examples.10)
    *   [agreementresolve](#AgreementsModule-agreementresolve)
        *   [Arguments](#AgreementsModule-Arguments.11)
        *   [Response](#AgreementsModule-Response.11)
            *   [📌 Examples](#AgreementsModule-📌Examples.11)
    *   [agreementstopdispute](#AgreementsModule-agreementstopdispute)
        *   [Arguments](#AgreementsModule-Arguments.12)
        *   [Response](#AgreementsModule-Response.12)
            *   [📌 Examples](#AgreementsModule-📌Examples.12)
    *   [agreementstopoffer](#AgreementsModule-agreementstopoffer)
        *   [Arguments](#AgreementsModule-Arguments.13)
        *   [Response](#AgreementsModule-Response.13)
            *   [📌 Examples](#AgreementsModule-📌Examples.13)

# Summary

The Agreements Module is an on-chain bilateral contract management system. The module can be used for proposing, accepting, updating, settling and closing either contracts contained purely on-chain, or hashed [Ricardian contracts](https://en.wikipedia.org/wiki/Ricardian_contract) stored elsewhere.

In addition to the base functionality, the module provides many other features such as a deposit escrow, fully functional dispute resolution using a mutually appointed arbitrator, invoices and subcontracting (linking to other contracts created using Agreements as master contracts).

# Agreements Module Flow

*   Use [agreementcreate](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementcreate) to create an offer to establish an agreement
    
    *   A valid offer requires a designated recipient pubkey in the transaction's op\_return
        
    *   The transaction id is called `offertxid` and it is used as a reference to the offer and (if accepted) contract data
        
*   Use [agreementstopoffer](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementstopoffer) to shut down an `offertxid` made using your pubkey or with your pubkey as the designated recipient
    

*   Use [agreementaccept](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementaccept) to accept a `offertxid` with your pubkey as the designated recipient
    
    *   The returned transaction id is the `agreementtxid` and it will be the reference for this agreement used by most of the other methods
        
*   Use [agreementamend](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementamend) to create a offer to update an existing `agreementtxid`
    

*   Use [agreementclose](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementclose) to create a offer to close an existing `agreementtxid`
    

*   Use [agreementdispute](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementdispute) to dispute an existing `agreementtxid`, [agreementstopdispute](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementstopdispute) to cancel the resulting dispute, or [agreementresolve](https://vleppo.atlassian.net/wiki/spaces/VLEPPO/pages/62685185/Agreements+Module#agreementresolve) to solve the dispute.
    

# Methods

## agreementaccept

**agreementaccept offertxid**

The `agreementaccept` method creates an offer acceptance transaction and returns the raw hex. The creator of this transaction must be the recipient of the offer being accepted for this RPC to be executed successfully.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`, which will identify the resulting offer acceptance transaction.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| offertxid | (string) | Transaction id of the offer to be accepted. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type” | (string) | the acceptance transaction type. Can be `agreement_create`, `agreement_amend` or `agreement_closure` |
| “signing\_pubkey” | (string) | the pubkey signing the acceptance transaction |
| “accepted\_offer” | (string) | `offertxid` that will be accepted |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementaccept 3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f89028bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140e77c1187e9d2f530c0a102ecb6ca05723b90fe7b1f0989e6fb3814eebab04f6774c72d78b341abae69583ca7c10e07ef386cde9926822047631a2cd0bef5f972a100af038001a7a10001ffffffff43f8ce931a620e7b64202edac85c6927f08b8146e3d6c922050da713709a225f020000004847304402202f16bcdd58f344c551ddae00354fa5a92ba4b2ab22a6d48ad1eee84e7e16850302207e6699e3620979a9a874833477a463416906bdb394bc7e5ceb23b412222340cc01ffffffff041027000000000000403e4da23ba00aa003800102af038001a7a12da22b802072d35b656216d3cb0a6fe6b14112d2aae7baf1be954c687378dded224a2b4e18810302080082020204cc00ca9a3b00000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc7804ee20e70000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000256a23a763018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b0100000000000000000000000000",
  "type": "agreement_create",
  "signing_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "accepted_offer": "3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b",
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementaccept", "params":["3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f89028bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140e77c1187e9d2f530c0a102ecb6ca05723b90fe7b1f0989e6fb3814eebab04f6774c72d78b341abae69583ca7c10e07ef386cde9926822047631a2cd0bef5f972a100af038001a7a10001ffffffff43f8ce931a620e7b64202edac85c6927f08b8146e3d6c922050da713709a225f020000004847304402202f16bcdd58f344c551ddae00354fa5a92ba4b2ab22a6d48ad1eee84e7e16850302207e6699e3620979a9a874833477a463416906bdb394bc7e5ceb23b412222340cc01ffffffff041027000000000000403e4da23ba00aa003800102af038001a7a12da22b802072d35b656216d3cb0a6fe6b14112d2aae7baf1be954c687378dded224a2b4e18810302080082020204cc00ca9a3b00000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc7804ee20e70000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000256a23a763018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b0100000000000000000000000000",
    "type": "agreement_create",
    "signing_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "accepted_offer": "3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b",
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f89028bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140e77c1187e9d2f530c0a102ecb6ca05723b90fe7b1f0989e6fb3814eebab04f6774c72d78b341abae69583ca7c10e07ef386cde9926822047631a2cd0bef5f972a100af038001a7a10001ffffffff43f8ce931a620e7b64202edac85c6927f08b8146e3d6c922050da713709a225f020000004847304402202f16bcdd58f344c551ddae00354fa5a92ba4b2ab22a6d48ad1eee84e7e16850302207e6699e3620979a9a874833477a463416906bdb394bc7e5ceb23b412222340cc01ffffffff041027000000000000403e4da23ba00aa003800102af038001a7a12da22b802072d35b656216d3cb0a6fe6b14112d2aae7baf1be954c687378dded224a2b4e18810302080082020204cc00ca9a3b00000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc7804ee20e70000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000256a23a763018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f89028bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140e77c1187e9d2f530c0a102ecb6ca05723b90fe7b1f0989e6fb3814eebab04f6774c72d78b341abae69583ca7c10e07ef386cde9926822047631a2cd0bef5f972a100af038001a7a10001ffffffff43f8ce931a620e7b64202edac85c6927f08b8146e3d6c922050da713709a225f020000004847304402202f16bcdd58f344c551ddae00354fa5a92ba4b2ab22a6d48ad1eee84e7e16850302207e6699e3620979a9a874833477a463416906bdb394bc7e5ceb23b412222340cc01ffffffff041027000000000000403e4da23ba00aa003800102af038001a7a12da22b802072d35b656216d3cb0a6fe6b14112d2aae7baf1be954c687378dded224a2b4e18810302080082020204cc00ca9a3b00000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc7804ee20e70000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000256a23a763018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e000000007b0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `txid` that identifies the offer acceptance transaction. Depending on the type of offer being accepted, `txid` will identify the new agreement creation, amendment or closure transaction.

## agreementaddress

**agreementaddress (pubkey)**

The `agreementaddress` method returns information about an agreement address according to a specific `pubkey`.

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
| "GlobalPk Agreements CC Address" | (string) | taking the agreement contract's EVAL code as a modifier, this is the public address that corresponds to the agreement contract's privkey, also known as Agreements CC's global address |
| "mypk Agreements CC Address" | (string) | taking the Agreements contract's EVAL code as a modifier, this is the Agreements Antara address from the pubkey of the user |
| "mypk Normal Address" | (string) | the normal public address of the pubkey used to launch the chain |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementaddress
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "success",
  "GlobalPk Agreements CC Address": "RXcgctoxBPVZuwSyZ7JD7kvKXGyA9uyEih",
  "GlobalPk Agreements CC Balance": 42.00070000,
  "GlobalPk Agreements Normal Address": "RKMpncH1SyUJojdc4PR7QYWgKFDS5Z4bxP",
  "GlobalPk Agreements Normal Balance": 0.00000000,
  "GlobalPk Agreements/Tokens CC Address": "RMJwiJoh3jVRFNp9CJHRCXpzadY312iR9d",
  "mypk Agreements CC Address": "RXL74ZZsRS1RH3TZk2iM6Z45jQnjdjMYUA",
  "mypk Agreements CC Balance": 0.00000000,
  "mypk Normal Address": "RGN1wAJ8fJhfYAjjQ7wTLq3nUTkRewYJSv",
  "mypk Normal Balance": 960046.13075885
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementaddress", "params":[]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "result": "success",
    "GlobalPk Agreements CC Address": "RXcgctoxBPVZuwSyZ7JD7kvKXGyA9uyEih",
    "GlobalPk Agreements CC Balance": 42.00070000,
    "GlobalPk Agreements Normal Address": "RKMpncH1SyUJojdc4PR7QYWgKFDS5Z4bxP",
    "GlobalPk Agreements Normal Balance": 0.00000000,
    "GlobalPk Agreements/Tokens CC Address": "RMJwiJoh3jVRFNp9CJHRCXpzadY312iR9d",
    "mypk Agreements CC Address": "RXL74ZZsRS1RH3TZk2iM6Z45jQnjdjMYUA",
    "mypk Agreements CC Balance": 0.00000000,
    "mypk Normal Address": "RGN1wAJ8fJhfYAjjQ7wTLq3nUTkRewYJSv",
    "mypk Normal Balance": 960046.13075885
  },
  "error": null,
  "id": "curltest"
}
```

## agreementamend

**agreementamend agreementtxid name memo deposit payment disputefee (arbitratorkey flags)**

The `agreementamend` method creates an agreement amendment offer transaction and returns the raw hex. The agreement will be superseded by the new amending agreement once this offer is accepted by the owner of the designated recipient pubkey using the `agreementaccept` method.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`. This `txid` is the `offertxid` that serves to identify the agreement amendment offer.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxid | (string) | Transaction id of the agreement that the offer will propose to amend. |
| name | (string) | The name of the proposed amending agreement. This field can hold up to 64 characters. |
| memo | (string) | A store of arbitrary data for the proposed amending agreement. This field can hold up to 2048 characters. |
| deposit | (number) | The amount of funds the recipient will have to send to the amending agreement’s escrow if the offer is accepted. This value must be set to at least 0.0001 coins. |
| payment | (number) | The amount of funds the recipient will have to send to the offer’s sender if the offer is accepted. This value must be set to 0 or above. |
| disputefee | (number) | The amount of funds any dispute claimant will have to pay in order to create a dispute for the amending agreement. This value must be set to at least 0.0001 coins, regardless if disputes are enabled or not. |
| arbitratorkey | (string, optional) | The pubkey of the party responsible for the arbitration of the proposed amending agreement. |
| flags | (number, optional) | A parameter that can enable/disable certain functionalities for the offer and resulting agreement.<br><br>Multiple flags can be set by passing the sum of each selected flag as a single parameter. (e.g. if both flags 4 and 8 need to be set, it can be done by passing 12 to the flags parameter)<br><br>Below is a list of flags available for `agreementamend`:<br><br>**1** (`AOF_AMENDMENT`) - Indicates to the consensus code that this offer is for an agreement amendment. **This flag is automatically set for** `agreementamend` **regardless of any user input**.<br><br>**2** (`AOF_CLOSEEXISTING`) - Indicates to the consensus code that this offer is for an agreement closure. **This flag is automatically unset for** `agreementamend` **regardless of any user input**.<br><br>**4** (`AOF_NOCANCEL`) - Disables `agreementstopoffer` referencing this offer for the offer's original sender.<br><br>**8** (`AOF_NODISPUTES`) - Disables dispute functionality by invalidating any dispute transactions for this agreement, regardless if an arbitrator is defined or not.<br><br>**16** (`AOF_NOUNLOCK`) - Disables unlocking functionality by invalidating any unlock transactions for this agreement. Currently, this flag is always set regardless of any user input.<br><br>**32** (`AOF_AWAITNOTARIES`) - Requires the offer, resulting agreement and any of its latest events to be notarized at least once (or confirmed at least 100 times) before allowing the agreement to be created or its state modified. Note that cancellation of this offer will not be possible until the offer has been notarized. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type” | (string) | the type of offer that will be broadcasted. For `agreementamend`, the type will always be `"offer_amend"` |
| “agreement\_to\_amend“ | (string) | the `agreementtxid` that will be amended if this offer is accepted |
| “new\_agreement\_name“ | (string) | the recorded name of the amending agreement |
| “new\_agreement\_memo“ | (string) | the recorded arbitrary data store of the amending agreement |
| “source\_key“ | (string) | the offer’s sender pubkey |
| “destination\_key“ | (string) | the offer’s recipient pubkey |
| “arbitrator\_pubkey“ | (string) | the arbitrator pubkey for the proposed agreement. Only shown if arbitrator key was defined. |
| “disputes\_enabled“ | (bool) | whether or not the amending agreement will have dispute functionality enabled. If arbitrator key is undefined or the `AOF_NODISPUTES` flag is set, will be `false`, otherwise is set to `true`. |
| “dispute\_fee“ | (number) | the recorded dispute fee of the amending agreement. Only shown if `"disputes_enabled"` is `true`. |
| “is\_cancellable\_by\_sender“ | (bool) | whether the offer can be cancelled using `agreementstopoffer` by the original sender. If the `AOF_NOCANCEL` flag is set, will be `false`, otherwise is set to `true`. |
| “required\_deposit“ | (number) | the recorded deposit amount of the amending agreement |
| “required\_offerorpayout“ | (number) | the recorded payment amount to offer’s sender if the offer is accepted |
| “notarisation\_required“ | (bool) | whether the offer and resulting agreement must be notarized before modifying its state is allowed. If the `AOF_AWAITNOTARIES` flag is set, will be `true`, otherwise is set to `false`. |
| “unlock\_enabled“ | (bool) | whether agreement unlocks are enabled. Due to them being currently unused, is always set to `false`. |
| “offer\_flags“ | (number) | the recorded flag value |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementamend 905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a "test_name" "test_memo" 10 0 1 03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f89018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e010000004847304402202ea6e90557370ffd7b4016d554e621827692abf2c0ef02391b0bfedc7278a04f022004003a035c29b3047d787b15b7157828eb25753bf2b3b345f480ed5b0225fbbd01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc70533e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000ba6a4cb7a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290392103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88118ac7cc8567caa5dce289fc0c38736d7f9f75eca90c39a97dc4dc53f803b75b9000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f00000000007c0100000000000000000000000000",
  "type": "offer_amend",
  "agreement_to_amend": "905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a",
  "new_agreement_name": "test_name",
  "new_agreement_memo": "test_memo",
  "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "arbitrator_pubkey": "03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88",
  "disputes_enabled": "true",
  "dispute_fee": 1.00000000,
  "is_cancellable_by_sender": "true",
  "required_deposit": 10.00000000,
  "required_offerorpayout": 0.00000000,
  "notarisation_required": "false",
  "unlock_enabled": "false",
  "offer_flags": 17,
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementamend", "params":["905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a", "test_name", "test_memo", "10", "0", "1", "03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f89018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e010000004847304402202ea6e90557370ffd7b4016d554e621827692abf2c0ef02391b0bfedc7278a04f022004003a035c29b3047d787b15b7157828eb25753bf2b3b345f480ed5b0225fbbd01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc70533e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000ba6a4cb7a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290392103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88118ac7cc8567caa5dce289fc0c38736d7f9f75eca90c39a97dc4dc53f803b75b9000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f00000000007c0100000000000000000000000000",
    "type": "offer_amend",
    "agreement_to_amend": "905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a",
    "new_agreement_name": "test_name",
    "new_agreement_memo": "test_memo",
    "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "arbitrator_pubkey": "03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88",
    "disputes_enabled": "true",
    "dispute_fee": 1.00000000,
    "is_cancellable_by_sender": "true",
    "required_deposit": 10.00000000,
    "required_offerorpayout": 0.00000000,
    "notarisation_required": "false",
    "unlock_enabled": "false",
    "offer_flags": 17,
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f89018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e010000004847304402202ea6e90557370ffd7b4016d554e621827692abf2c0ef02391b0bfedc7278a04f022004003a035c29b3047d787b15b7157828eb25753bf2b3b345f480ed5b0225fbbd01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc70533e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000ba6a4cb7a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290392103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88118ac7cc8567caa5dce289fc0c38736d7f9f75eca90c39a97dc4dc53f803b75b9000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f00000000007c0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
9b2062d5f4e886af86ab701bc0a43e8054885f2b9b3633f6ce3c49e9280b9579
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f89018bae7ca6cc9191927fdd359622e1f6a3faa8230a1fc8aef08028fa264c98093e010000004847304402202ea6e90557370ffd7b4016d554e621827692abf2c0ef02391b0bfedc7278a04f022004003a035c29b3047d787b15b7157828eb25753bf2b3b345f480ed5b0225fbbd01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204cc70533e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000ba6a4cb7a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290392103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88118ac7cc8567caa5dce289fc0c38736d7f9f75eca90c39a97dc4dc53f803b75b9000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f00000000007c0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "9b2062d5f4e886af86ab701bc0a43e8054885f2b9b3633f6ce3c49e9280b9579",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `offertxid` that identifies the agreement amendment offer transaction.

## agreementclose

**agreementclose agreementtxid name memo payment**

The `agreementclose` method creates an agreement closure offer transaction and returns the raw hex. The agreement will be closed once this offer is accepted by the owner of the designated recipient pubkey using the `agreementaccept` method.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`. This `txid` is the `offertxid` that serves to identify the agreement closure offer.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxid | (string) | Transaction id of the offer. |
| name | (string) | The new name of the agreement to be closed. This field can hold up to 64 characters. |
| memo | (string) | A new store of arbitrary data for the agreement to be closed. This field can hold up to 2048 characters. |
| payment | (number) | The amount of funds the recipient will have to send to the offer’s sender if the offer is accepted. This value must be set to 0 or above. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type” | (string) | the type of offer that will be broadcasted. For `agreementclose`, the type will always be `"offer_close"` |
| “agreement\_to\_close“ | (string) | the `agreementtxid` that will be closed if this offer is accepted |
| “new\_agreement\_name“ | (string) | the recorded new name of the agreement if it is closed |
| “new\_agreement\_memo“ | (string) | the recorded new arbitrary data store of the agreement if it is closed |
| “source\_key“ | (string) | the offer’s sender pubkey |
| “destination\_key“ | (string) | the offer’s recipient pubkey |
| “required\_offerorpayout“ | (number) | the recorded payment amount to offer’s sender if the agreement closure is accepted |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementclose 02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb "test_name" "test_memo" 10
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f890107084e8b17d2c710b0e71df43e78d62dba15c671441321c8a9908876e870b5640100000049483045022100cb75f0412ff4255f67db2ee36a210f0f03008953bc81dc006bb9adae38f390bf02201aa0ea3b1d220dafa15d8269650529abbaea900750ec7c1a194388c90d37d37301ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccc044f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390013eb6306f3d0dc3bffe2fbf393d600b708d45931edaa23f4fbe1edd28c0fb7a102102700000000000000ca9a3b00000000102700000000000009746573745f6e616d6509746573745f6d656d6f0000000000840100000000000000000000000000",
  "type": "offer_close",
  "agreement_to_close": "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb",
  "new_agreement_name": "test_name",
  "new_agreement_memo": "test_memo",
  "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "required_offerorpayout": 10.00000000,
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementclose", "params":["02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb", "test_name", "test_memo", "10"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f890107084e8b17d2c710b0e71df43e78d62dba15c671441321c8a9908876e870b5640100000049483045022100cb75f0412ff4255f67db2ee36a210f0f03008953bc81dc006bb9adae38f390bf02201aa0ea3b1d220dafa15d8269650529abbaea900750ec7c1a194388c90d37d37301ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccc044f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390013eb6306f3d0dc3bffe2fbf393d600b708d45931edaa23f4fbe1edd28c0fb7a102102700000000000000ca9a3b00000000102700000000000009746573745f6e616d6509746573745f6d656d6f0000000000840100000000000000000000000000",
    "type": "offer_close",
    "agreement_to_close": "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb",
    "new_agreement_name": "test_name",
    "new_agreement_memo": "test_memo",
    "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "required_offerorpayout": 10.00000000,
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f890107084e8b17d2c710b0e71df43e78d62dba15c671441321c8a9908876e870b5640100000049483045022100cb75f0412ff4255f67db2ee36a210f0f03008953bc81dc006bb9adae38f390bf02201aa0ea3b1d220dafa15d8269650529abbaea900750ec7c1a194388c90d37d37301ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccc044f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390013eb6306f3d0dc3bffe2fbf393d600b708d45931edaa23f4fbe1edd28c0fb7a102102700000000000000ca9a3b00000000102700000000000009746573745f6e616d6509746573745f6d656d6f0000000000840100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
c4f228ce588838f928ce269992dabc7882c1cc17d096d070c624ab668729e694
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f890107084e8b17d2c710b0e71df43e78d62dba15c671441321c8a9908876e870b5640100000049483045022100cb75f0412ff4255f67db2ee36a210f0f03008953bc81dc006bb9adae38f390bf02201aa0ea3b1d220dafa15d8269650529abbaea900750ec7c1a194388c90d37d37301ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccc044f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390013eb6306f3d0dc3bffe2fbf393d600b708d45931edaa23f4fbe1edd28c0fb7a102102700000000000000ca9a3b00000000102700000000000009746573745f6e616d6509746573745f6d656d6f0000000000840100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "c4f228ce588838f928ce269992dabc7882c1cc17d096d070c624ab668729e694",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `offertxid` that identifies the agreement closure offer transaction.

## agreementcreate

**agreementcreate destkey name memo deposit payment disputefee (arbitratorkey refagreementtxid flags)**

The `agreementcreate` method creates an offer transaction for a new agreement and returns the raw hex. The agreement will be fully set up once this offer is accepted by the owner of the designated recipient pubkey using the `agreementaccept` method.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid`. This `txid` is the `offertxid` that serves to identify the offer.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| destkey | (string) | The pubkey of the offer’s intended recipient. |
| name | (string) | The name of the proposed agreement. This field can hold up to 64 characters. |
| memo | (string) | A store of arbitrary data for the proposed agreement. This field can hold up to 2048 characters. |
| deposit | (number) | The amount of funds the recipient will have to send to the agreement’s escrow if the offer is accepted. This value must be set to at least 0.0001 coins. |
| payment | (number) | The amount of funds the recipient will have to send to the offer’s sender if the offer is accepted. This value must be set to 0 or above. |
| disputefee | (number) | The amount of funds any dispute claimant will have to pay in order to create a dispute for the agreement. This value must be set to at least 0.0001 coins, regardless if disputes are enabled or not. |
| arbitratorkey | (string, optional) | The pubkey of the party responsible for the arbitration of the proposed agreement. |
| refagreementtxid | (string, optional) | Transaction ID of an existing agreement where the offer’s sender or recipient is a relevant party. If this offer is accepted, the resulting agreement’s transaction ID will be shown when using the `agreementreferences` RPC and passing `refagreementtxid` as a parameter. |
| flags | (number, optional) | A parameter that can enable/disable certain functionalities for the offer and resulting agreement.<br><br>Multiple flags can be set by passing the sum of each selected flag as a single parameter. (e.g. if both flags 4 and 8 need to be set, it can be done by passing 12 to the flags parameter)<br><br>Below is a list of flags available for `agreementcreate`:<br><br>**1** (`AOF_AMENDMENT`) - Indicates to the consensus code that this offer is for an agreement amendment. **This flag is automatically unset for** `agreementcreate` **regardless of any user input**.<br><br>**2** (`AOF_CLOSEEXISTING`) - Indicates to the consensus code that this offer is for an agreement closure. **This flag is automatically unset for** `agreementcreate` **regardless of any user input**.<br><br>**4** (`AOF_NOCANCEL`) - Disables `agreementstopoffer` referencing this offer for the offer's original sender.<br><br>**8** (`AOF_NODISPUTES`) - Disables dispute functionality by invalidating any dispute transactions for this agreement, regardless if an arbitrator is defined or not.<br><br>**16** (`AOF_NOUNLOCK`) - Disables unlocking functionality by invalidating any unlock transactions for this agreement. Currently, this flag is always set regardless of any user input.<br><br>**32** (`AOF_AWAITNOTARIES`) - Requires the offer, resulting agreement and any of its latest events to be notarized at least once (or confirmed at least 100 times) before allowing the agreement to be created or its state modified. Note that cancellation of this offer will not be possible until the offer has been notarized. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type” | (string) | the type of offer that will be broadcasted. For `agreementcreate`, the type will always be `"offer_create"` |
| “agreement\_name“ | (string) | the recorded name of the agreement |
| “agreement\_memo“ | (string) | the recorded arbitrary data store of the agreement |
| “source\_key“ | (string) | the offer’s sender pubkey |
| “destination\_key“ | (string) | the offer’s recipient pubkey |
| “arbitrator\_pubkey“ | (string) | the arbitrator pubkey for the proposed agreement. Only shown if arbitrator key was defined. |
| “disputes\_enabled“ | (bool) | whether or not the agreement will have dispute functionality enabled. If arbitrator key is undefined or the `AOF_NODISPUTES` flag is set, will be `false`, otherwise is set to `true`. |
| “dispute\_fee“ | (number) | the recorded dispute fee of the agreement. Only shown if `"disputes_enabled"` is `true`. |
| “is\_cancellable\_by\_sender“ | (bool) | whether the offer can be cancelled using `agreementstopoffer` by the original sender. If the `AOF_NOCANCEL` flag is set, will be `false`, otherwise is set to `true`. |
| “required\_deposit“ | (number) | the recorded deposit amount of the agreement |
| “required\_offerorpayout“ | (number) | the recorded payment amount to offer’s sender if the offer is accepted |
| “notarisation\_required“ | (bool) | whether the offer and resulting agreement must be notarized before modifying its state is allowed. If the `AOF_AWAITNOTARIES` flag is set, will be `true`, otherwise is set to `false`. |
| “unlock\_enabled“ | (bool) | whether agreement unlocks are enabled. Due to them being currently unused, is always set to `false`. |
| “offer\_flags“ | (number) | the recorded flag value |
| “result“ | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementcreate 037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039 "test_name" "test_memo" 10 0 1
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f890198a193f7db3b2dd95f4d999c9b5b0460d6c12d00aaba5545246a98ff727f886c00000000494830450221009b89631107d8566f3416d0ff482d0b8a76c3991857d7f515118c757a67acc0f8022040730d9d39f549b20b7e0c13c7e61288f15d794521c719c237d8f09695b8a64901ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccb0ef3e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390010000000000000000000000000000000000000000000000000000000000000000000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f0000000000780100000000000000000000000000",
  "type": "offer_create",
  "agreement_name": "test_name",
  "agreement_memo": "test_memo",
  "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "disputes_enabled": "false",
  "is_cancellable_by_sender": "true",
  "required_deposit": 10.00000000,
  "required_offerorpayout": 0.00000000,
  "notarisation_required": "false",
  "unlock_enabled": "false",
  "offer_flags": 16,
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementcreate", "params":["037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039" ,"test_name" ,"test_memo", "10", "0", "1"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f890198a193f7db3b2dd95f4d999c9b5b0460d6c12d00aaba5545246a98ff727f886c00000000494830450221009b89631107d8566f3416d0ff482d0b8a76c3991857d7f515118c757a67acc0f8022040730d9d39f549b20b7e0c13c7e61288f15d794521c719c237d8f09695b8a64901ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccb0ef3e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390010000000000000000000000000000000000000000000000000000000000000000000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f0000000000780100000000000000000000000000",
    "type": "offer_create",
    "agreement_name": "test_name",
    "agreement_memo": "test_memo",
    "source_key": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "destination_key": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "disputes_enabled": "false",
    "is_cancellable_by_sender": "true",
    "required_deposit": 10.00000000,
    "required_offerorpayout": 0.00000000,
    "notarisation_required": "false",
    "unlock_enabled": "false",
    "offer_flags": 16,
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f890198a193f7db3b2dd95f4d999c9b5b0460d6c12d00aaba5545246a98ff727f886c00000000494830450221009b89631107d8566f3416d0ff482d0b8a76c3991857d7f515118c757a67acc0f8022040730d9d39f549b20b7e0c13c7e61288f15d794521c719c237d8f09695b8a64901ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccb0ef3e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390010000000000000000000000000000000000000000000000000000000000000000000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f0000000000780100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f890198a193f7db3b2dd95f4d999c9b5b0460d6c12d00aaba5545246a98ff727f886c00000000494830450221009b89631107d8566f3416d0ff482d0b8a76c3991857d7f515118c757a67acc0f8022040730d9d39f549b20b7e0c13c7e61288f15d794521c719c237d8f09695b8a64901ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b8020c1e634c3059d5b349fdb828d91a79575eb53abe6639166aa4d08070bc6133415810302040082020204ccb0ef3e7100000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000996a4c96a76f012102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29221037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390010000000000000000000000000000000000000000000000000000000000000000000ca9a3b00000000000000000000000000e1f5050000000009746573745f6e616d6509746573745f6d656d6f0000000000780100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `offertxid` that represents the offer.

## agreementdispute

**agreementdispute agreementtxid (disputememo isdisputefinal)**

The `agreementdispute` method creates an agreement dispute transaction and returns the raw hex. This transaction will cost the sender a fee equal to the dispute fee defined for the agreement. Only allowed for members of the agreement (sender pubkey must be either the offeror or signer pubkey of the original agreement).

`agreementdispute` is only available if the agreement has an arbitrator pubkey defined in its accepted `offertxid`, and the `offertxid` does not have the `AOF_NODISPUTES` flag set.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid` identifying the agreement dispute transaction.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxid | (string) | Transaction id of the offer. |
| disputememo | (string, optional) | A store of arbitrary data for the dispute. This field can hold up to 2048 characters. |
| isdisputefinal | (bool, optional) | Whether or not the dispute is able to be cancelled using `agreementstopdispute`. If set to 1 or `true`, the dispute will not be able to be cancelled, otherwise it can be cancelled by the dispute's claimant or the agreement's arbitrator using `agreementstopdispute`. Default is 0. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type“ | (string) | the type of transaction that will be broadcasted. For `agreementdispute`, the type will always be `"agreement_dispute"` |
| “claimant\_pubkey“ | (string) | the dispute’s claimant (creator) pubkey |
| “defendant\_pubkey“ | (string) | the dispute’s defendant pubkey |
| “reference\_agreement“ | (string) | the ID of the agreement being disputed |
| “dispute\_memo“ | (string) | the recorded arbitrary data store of the dispute |
| “dispute\_flags” | (number) | the recorded flag value. If `isdisputefinal` is set to 1, this parameter will return 1, otherwise will return 0. |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementdispute c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f89027624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac300000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e814000fd4457763b817a19b4c44545f31d1c2b4015fb2ffd190d2da53fb68c60586c2fb551a00f074ecae534eebf62e88f61ebf2a316543388e07ea1ef7b49c55ea0a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff79950b28e9493ccef633369b2b5f8854803ea4c01b70ab86af86e8f4d562209b0100000049483045022100915206f5c2c6e271963c5f1c61c57eb390b3fd0219176b2e2c215c0011385e3502200a070a4f3315492f6518a35e66135d9306a51babe02945e359e51a51a1ca344d01ffffffff0300e1f50500000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc7072486b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000496a47a764017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac32102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2920000000000007e0100000000000000000000000000",
  "type": "agreement_dispute",
  "claimant_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "defendant_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
  "dispute_memo": "",
  "dispute_flags": 0,
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementdispute", "params":["c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f89027624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac300000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e814000fd4457763b817a19b4c44545f31d1c2b4015fb2ffd190d2da53fb68c60586c2fb551a00f074ecae534eebf62e88f61ebf2a316543388e07ea1ef7b49c55ea0a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff79950b28e9493ccef633369b2b5f8854803ea4c01b70ab86af86e8f4d562209b0100000049483045022100915206f5c2c6e271963c5f1c61c57eb390b3fd0219176b2e2c215c0011385e3502200a070a4f3315492f6518a35e66135d9306a51babe02945e359e51a51a1ca344d01ffffffff0300e1f50500000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc7072486b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000496a47a764017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac32102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2920000000000007e0100000000000000000000000000",
    "type": "agreement_dispute",
    "claimant_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
    "dispute_memo": "",
    "dispute_flags": 0,
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f89027624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac300000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e814000fd4457763b817a19b4c44545f31d1c2b4015fb2ffd190d2da53fb68c60586c2fb551a00f074ecae534eebf62e88f61ebf2a316543388e07ea1ef7b49c55ea0a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff79950b28e9493ccef633369b2b5f8854803ea4c01b70ab86af86e8f4d562209b0100000049483045022100915206f5c2c6e271963c5f1c61c57eb390b3fd0219176b2e2c215c0011385e3502200a070a4f3315492f6518a35e66135d9306a51babe02945e359e51a51a1ca344d01ffffffff0300e1f50500000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc7072486b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000496a47a764017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac32102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2920000000000007e0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f89027624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac300000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e814000fd4457763b817a19b4c44545f31d1c2b4015fb2ffd190d2da53fb68c60586c2fb551a00f074ecae534eebf62e88f61ebf2a316543388e07ea1ef7b49c55ea0a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff79950b28e9493ccef633369b2b5f8854803ea4c01b70ab86af86e8f4d562209b0100000049483045022100915206f5c2c6e271963c5f1c61c57eb390b3fd0219176b2e2c215c0011385e3502200a070a4f3315492f6518a35e66135d9306a51babe02945e359e51a51a1ca344d01ffffffff0300e1f50500000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc7072486b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000496a47a764017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac32102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce2920000000000007e0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `disputetxid` that identifies the contract dispute. This dispute can now be cancelled by the claimant or arbitrator using the `agreementstopdispute` method, or resolved by an arbitrator using the `agreementresolve` method.

## agreementeventlog

**agreementeventlog agreementtxid (filter samplenum reverse)**

The `agreementeventlog` method returns an array of event (amendment, closure, dispute, dispute cancellation & resolution) transaction IDs for the specified `agreementtxid`. The size and sorting of the array can be configured using the `reverse` and `samplenum` parameters.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxid | (string) | the ID of the agreement to examine |
| filter | (string, optional) | Filter keyword for returning specific types of event IDs. The list of valid keywords are as follows:<br><br>“all” - return every type of event, without filtering<br><br>“amendments” - only return amending agreement IDs<br><br>“closures” - only return agreement closure IDs<br><br>“disputes” - only return agreement dispute IDs<br><br>“disputecancels” - only return agreement dispute cancellation IDs<br><br>“resolutions” - only return agreement dispute resolution IDs<br><br>Default is “all”. |
| samplenum | (number, optional) | maximum amount of IDs to retrieve. If 0 or unspecified, returns all event IDs |
| reverse | (bool, optional) | Can be "true" or "false". If set to "true", sorts event IDs from latest to oldest, if set to "false", sorts event IDs from oldest to latest. Default is "false". |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| eventtxids | (array of strings) | transaction IDs of agreement events |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementeventlog c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
[
  "97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9",
  "eef43fa0d95539c1e509249fa219bf6f0fa1e1c4d32399f9bbe0f44bb8512c00",
  "61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6",
  "57632991b4472b368955ac33b1ffa5dfb5e3d53bb16c65d1cbcf7ad9a9b01548"
]
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementeventlog", "params":["c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": [
    "97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9",
    "eef43fa0d95539c1e509249fa219bf6f0fa1e1c4d32399f9bbe0f44bb8512c00",
    "61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6",
    "57632991b4472b368955ac33b1ffa5dfb5e3d53bb16c65d1cbcf7ad9a9b01548"
  ],
  "error": null,
  "id": "curltest"
}
```

## agreementinfo

**agreementinfo txid**

The `agreementinfo` method returns information about any type of transaction created by the Agreements Module.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| txid | (string) | ID of an Agreements Module transaction. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| result | (string) | whether the command executed successfully |
| txid | (string) | ID of the transaction being examined |
| type | (string) | the type of the transaction being examined. There are 7 types of transactions in Agreements: offers, offer cancellations, agreements, closures, disputes, dispute cancellations and dispute resolutions. |

The following information will be displayed based on the transaction type.

For offer transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “source\_key“ | (string) | the offer’s sender pubkey |
| “destination\_key“ | (string) | the offer’s recipient pubkey |
| “offer\_type” | (string) | the type of offer. There are three types: `agreement_create`, `agreement_amend` and `agreement_close` |
| “agreement\_to\_amend“ | (string) | the `agreementtxid` that is amended if this offer is accepted. Only shown if `offer_type` is `agreement_amend`. |
| “agreement\_to\_close“ | (string) | the `agreementtxid` that is closed if this offer is accepted. Only shown if `offer_type` is `agreement_amend`. |
| “reference\_agreement” | (string) | the agreement ID that this offer is referring to. Only shown if `offer_type` is `agreement_create`. |
| “arbitrator\_pubkey“ | (string) | the arbitrator pubkey for the proposed agreement. Only shown if arbitrator key was defined. |
| “disputes\_enabled“ | (bool) | whether or not the agreement will have dispute functionality enabled. If arbitrator key is undefined or the `AOF_NODISPUTES` flag is set in the offer, will be `false`, otherwise is set to `true`. |
| “dispute\_fee“ | (number) | the dispute fee of the proposed agreement. Only shown if `"disputes_enabled"` is `true`. |
| “required\_deposit“ | (number) | the required deposit amount of the proposed agreement. Only shown if `offer_type` is `agreement_create` or `agreement_amend`. |
| “proposed\_agreement\_name“ | (string) | the name of the proposed agreement or closure |
| “proposed\_agreement\_memo“ | (string) | the arbitrary data of the proposed agreement or closure |
| “is\_cancellable\_by\_sender“ | (bool) | whether the offer can be cancelled using `agreementstopoffer` by the original sender. If the `AOF_NOCANCEL` flag is set, will be `false`, otherwise is set to `true`. |
| “notarisation\_required“ | (bool) | whether the offer and resulting agreement must be notarized before modifying its state is allowed. If the `AOF_AWAITNOTARIES` flag is set, will be `true`, otherwise is set to `false`. |
| “unlock\_enabled“ | (bool) | whether agreement unlocks are enabled. Due to them being currently unused, is always set to `false`. |
| “offer\_flags“ | (number) | the offer’s raw flag value |
| “status” | (string) | the status of the offer. There are 5 types of status for offers:<br><br>active - offer is open for acceptance or cancellation<br><br>accepted - offer is accepted by recipient<br><br>cancelled - offer is rejected by sender or recipient<br><br>deprecated - offer is open, but cannot be accepted due to it proposing to amend or close an agreement that has already been amended/closed by a later offer<br><br>expired - offer has been open for more than ~90 days and can no longer be accepted |
| “status\_txid” | (string) | the ID of the transaction responsible for the offer's current status shown above. Only shown if status is “accepted” or “cancelled”. |

For offer cancellation transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| offer\_txid | (string) | ID of the cancelled offer |
| cancelling\_pubkey | (string) | the pubkey that created and signed this transaction |
| cancel\_memo | (string) | the arbitrary data of the offer cancellation. Only shown if not empty. |

For agreement transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “offeror\_pubkey“ | (string) | the pubkey that proposed the agreement’s creation |
| “signing\_pubkey“ | (string) | the pubkey that accepted the proposal for the agreement’s creation |
| “accepted\_offer“ | (string) | the transaction ID of the initial offer that was accepted |
| “latest\_event\_txid“ | (string) | the transaction ID of the latest event concerning the agreement. Only shown if any events related to the agreement exist. |
| “status” | (string) | the status of the agreement. There are 6 types of status for offers:<br><br>active - agreement is open, with no disputes recorded<br><br>amended - agreement has been superseded by another agreement<br><br>arbitrated - agreement has been closed as part of a dispute resolution<br><br>suspended - agreement is under dispute<br><br>unsuspended - agreement has had its latest dispute cleared and is once again open<br><br>closed - agreement has been closed by mutual assent between the agreement parties |
| “agreement\_name“ | (string) | the name of the agreement |
| “agreement\_memo“ | (string) | the arbitrary data of the agreement |
| “arbitrator\_pubkey“ | (string) | the arbitrator pubkey of the agreement. Only shown if arbitrator exists for this agreement. |
| “disputes\_enabled“ | (bool) | whether or not the agreement has dispute functionality enabled. If arbitrator key is undefined or the `AOF_NODISPUTES` flag is set in the offer, will be `false`, otherwise is `true` |
| “dispute\_fee“ | (number) | the dispute fee of the agreement. Only shown if `"disputes_enabled"` is `true` |
| “deposit“ | (number) | the deposit amount held in the agreement escrow |
| “notarisation\_required“ | (bool) | whether the agreement and its latest event must be notarized before modifying its state is allowed. If the `AOF_AWAITNOTARIES` flag is set in the accepted offer, will be `true`, otherwise is `false`. |
| “unlock\_enabled“ | (bool) | whether agreement unlocks are enabled. Due to them being currently unused, is always set to `false`. |
| “is\_amendment“ | (bool) | whether this agreement is an amendment of a previous agreement. If it is, returns `true`, otherwise returns `false`. |
| “amended\_agreement“ | (string) | if `is_amendment` is `true`, returns transaction ID of the previous agreement that was amended. |
| “reference\_agreement” | (string) | if `is_amendment` is `false`, returns transaction ID of the agreement that this agreement’s initial offer is referencing. Only shown if `refagreementtxid` in the original offer is defined. |

For agreement closure transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “offeror\_pubkey“ | (string) | the pubkey that proposed the agreement’s closure |
| “signing\_pubkey“ | (string) | the pubkey that accepted the proposal for the agreement’s closure |
| “accepted\_offer“ | (string) | the transaction ID of the initial offer that was accepted |
| “closed\_agreement“ | (string) | the transaction ID of the agreement that was closed |
| “offerorpayout“ | (number) | the amount that was sent to the sender of the offer |
| “signerpayout” | (number) | the amount that was sent to the recipient/signer of the offer |
| “total\_deposit“ | (number) | the total deposit amount that was withdrawn from the closed agreement’s escrow |

For agreement dispute transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “agreement\_txid” | (string) | ID of the agreement being disputed and suspended |
| "claimant\_pubkey” | (string) | pubkey of the dispute’s claimant (creator) |
| "defendant\_pubkey” | (string) | pubkey of the dispute’s defendant |
| “is\_final\_dispute” | (bool) | can be `true` or `false` depending on whether the dispute prohibits its own cancellation |
| “dispute\_flags" | (number) | the dispute’s raw flag value |
| “is\_active” | (bool) | can be `true` or `false` depending on whether the dispute is still active |
| “event\_txid“ | (string) | If `is_active` is `false`, this is the cancellation or resolution ID for this dispute. |
| “dispute\_memo“ | (string) | the arbitrary data of the dispute. Only shown if it is defined. |

For agreement dispute cancellation transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “cancelling\_pubkey“ | (string) | the pubkey that created and signed this transaction |
| “reference\_dispute” | (string) | if `is_amendment` is `false`, returns transaction ID of the agreement that this agreement’s initial offer is referencing. Only shown if `refagreementtxid` in the original offer is defined. |
| “reference\_agreement” | (string) | if `is_amendment` is `false`, returns transaction ID of the agreement that this agreement’s initial offer is referencing. Only shown if `refagreementtxid` in the original offer is defined. |
| “cancel\_memo“ | (string) | the arbitrary data of the dispute cancellation. Only shown if it is defined. |

For agreement dispute resolution transactions:

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “agreement\_txid” | (string) | ID of the agreement being disputed and closed |
| “resolved\_dispute” | (string) | ID of the dispute being resolved |
| “deposit\_payout\_to\_claimant“ | (number) | the amount that was sent to the claimant of the dispute |
| “deposit\_payout\_to\_defendant” | (number) | the amount that was sent to the defendant of the dispute |
| “total\_deposit“ | (number) | the total deposit amount that was withdrawn from the closed agreement’s escrow |
| “resolution\_memo“ | (string) | the arbitrary data of the dispute. Only shown if it is defined. |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementinfo 905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "success",
  "txid": "905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a",
  "type": "agreement_create",
  "offeror_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "signing_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "accepted_offer": "3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b",
  "latest_event_txid": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
  "status": "amended",
  "agreement_name": "test_name",
  "agreement_memo": "test_memo",
  "disputes_enabled": "false",
  "deposit": 10.00000000,
  "notarisation_required": "false",
  "unlock_enabled": "false",
  "is_amendment": "false"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementinfo", "params":["905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "result": "success",
    "txid": "905bb703f853dcc47da9390ca9ec759f7f6d73380cfc89e2dca5ca6785ccc78a",
    "type": "agreement_create",
    "offeror_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "signing_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "accepted_offer": "3e09984c26fa2880f0aec81f0a23a8faa3f6e1229635dd7f929191cca67cae8b",
    "latest_event_txid": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
    "status": "amended",
    "agreement_name": "test_name",
    "agreement_memo": "test_memo",
    "disputes_enabled": "false",
    "deposit": 10.00000000,
    "notarisation_required": "false",
    "unlock_enabled": "false",
    "is_amendment": "false"
  },
  "error": null,
  "id": "curltest"
}
```

## agreementinventory

**agreementinventory (pubkey)**

The `agreementinventory` method returns a sorted list of all agreements in the blockchain where the specified `pubkey` is an offeror, signer or arbitrator.

If no `pubkey` is provided, the `pubkey` used to launch the daemon is the default.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| pubkey | (string, optional) | the pubkey to examine |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| “offeror“ | (array of strings) | list of agreement IDs where specified pubkey is the offeror |
| “signer“ | (array of strings) | list of agreement IDs where specified pubkey is the signer |
| “arbitrator“ | (array of strings) | list of agreement IDs where specified pubkey is the arbitrator |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementinventory
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "offeror": [
    "550cc8468da3742f3592b48571e55ad34160d3ecbf65c49b6883cbf5b5647239",
    "ff45dd012a9fa1a8fd096dd8a255b480d4bc512cfe2d30601fb3b9e61d03ff5c",
    "61e0552c36eb11c8dac59d8cdf6bcd6d653812ff92dfb333536cb3082d9de280",
    "fcef2ed9abf730d966c322103519af1add4dce4edc7295859fd5bb97d627e0a1",
    "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb",
    "4ce42b3334b202dd712471c2a25fbbd1f50635fc71ba24f1daae840d3213bdee"
  ],
  "signer": [
  ],
  "arbitrator": [
  ]
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementinventory", "params":[]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "offeror": [
      "550cc8468da3742f3592b48571e55ad34160d3ecbf65c49b6883cbf5b5647239",
      "ff45dd012a9fa1a8fd096dd8a255b480d4bc512cfe2d30601fb3b9e61d03ff5c",
      "61e0552c36eb11c8dac59d8cdf6bcd6d653812ff92dfb333536cb3082d9de280",
      "fcef2ed9abf730d966c322103519af1add4dce4edc7295859fd5bb97d627e0a1",
      "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb",
      "4ce42b3334b202dd712471c2a25fbbd1f50635fc71ba24f1daae840d3213bdee"
    ],
    "signer": [
    ],
    "arbitrator": [
    ]
  },
  "error": null,
  "id": "curltest"
}
```

## agreementlist

**agreementlist (filtertype filtertxid filterdeposit pubkey)**

The `agreementlist` method returns an array of every offer and agreement transaction ID in the blockchain related to the pubkey used to launch the daemon. The array can be filtered by using additional parameters shown below.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| filtertype | (string, optional) | Filter keyword for returning specific types of transaction IDs. The list of valid keywords are as follows:<br><br>all - return every type of transaction, without filtering<br><br>offers - only return offer IDs<br><br>agreements - only return agreement IDs<br><br>Default is all. |
| filtertxid | (string, optional) | If specified, offers that do not reference or are related to this agreement ID will be discarded from the returned list. Has no effect on agreement IDs. |
| filterdeposit | (number, optional) | If specified and is more than 0, agreements that do not contain the specified amount in their deposit escrow will be discarded from the returned list. Has no effect on offer IDs. |
| pubkey | (string, optional) | If specified, offer and agreement creation transaction IDs that do not contain the signature of the specified pubkey will be discarded from the returned list. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| txids | (array of strings) | transaction IDs of offers and agreements |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementlist
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
[
  "b5d2488b43101bc204c9370642b34f33cb0e3af27a38559fa7495c82ed16282b",
  "9f199b77ada03a361374a6bafcf089c544ac60121d09a91713962428f96e4598",
  "c4c15f3c02bfcda8a6fd1010361c49c602ee79979307c98fa00094bf4bfe7f5c",
  "93944a357c4a5a8b4b051e2c05a93294f3ae80cac162b3f725469f8ec6865d58",
  "600a17e75eb97de5846ebad81b1b0ecdf40db2d08363993ab68f0a28bcf0c90f",
  "8fc649ccd2a80cbd892fc67b6a0ca7ca98177798cf939efee234dbbc004da01b",
  "d51772cbed3732e6b8bfe1c52e24f11ef3ea86aeb675639645ed02307154f05c",
  "8920f0342e0d8e985ec0c81cc0724decb459517d8dcf9c167f77339eb68193d2",
  "ee6d7cf192fac1ceb554e3471824dc3652e7f76fa12dbc556db794df24b28f07",
  "aff637ca746ea31551f559425d34b8367e2fb37a764218cfd66949dda38c9935",
  "35b57b46d11ea4da72286dcfcd60cf1ec49bef31e4ea4ed0735008be93312012",
  "5d878778538f443fb0a9df95ea286ea9063197d285e7d160e56eb67f70cd5f63",
  "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb"
]
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementlist", "params":[]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": [
    "b5d2488b43101bc204c9370642b34f33cb0e3af27a38559fa7495c82ed16282b",
    "9f199b77ada03a361374a6bafcf089c544ac60121d09a91713962428f96e4598",
    "c4c15f3c02bfcda8a6fd1010361c49c602ee79979307c98fa00094bf4bfe7f5c",
    "93944a357c4a5a8b4b051e2c05a93294f3ae80cac162b3f725469f8ec6865d58",
    "600a17e75eb97de5846ebad81b1b0ecdf40db2d08363993ab68f0a28bcf0c90f",
    "8fc649ccd2a80cbd892fc67b6a0ca7ca98177798cf939efee234dbbc004da01b",
    "d51772cbed3732e6b8bfe1c52e24f11ef3ea86aeb675639645ed02307154f05c",
    "8920f0342e0d8e985ec0c81cc0724decb459517d8dcf9c167f77339eb68193d2",
    "ee6d7cf192fac1ceb554e3471824dc3652e7f76fa12dbc556db794df24b28f07",
    "aff637ca746ea31551f559425d34b8367e2fb37a764218cfd66949dda38c9935",
    "35b57b46d11ea4da72286dcfcd60cf1ec49bef31e4ea4ed0735008be93312012",
    "5d878778538f443fb0a9df95ea286ea9063197d285e7d160e56eb67f70cd5f63",
    "02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb"
  ],
  "error": null,
  "id": "curltest"
}
```

## agreementreferences

**agreementreferences agreementtxid**

The `agreementreferences` method returns an array of agreement transaction IDs in the blockchain that reference the specified agreement transaction ID (have their offer's `refagreementtxid` field point to specified agreement).

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxid | (string) | the agreement transaction ID to check for |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| agreementtxids | (array of strings) | transaction IDs of reference agreements |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementreferences 02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
[
  "4ce42b3334b202dd712471c2a25fbbd1f50635fc71ba24f1daae840d3213bdee",
  "550cc8468da3742f3592b48571e55ad34160d3ecbf65c49b6883cbf5b5647239",
  "fcef2ed9abf730d966c322103519af1add4dce4edc7295859fd5bb97d627e0a1"
]
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementreferences", "params":["02a1b70f8cd2ede1fbf423aaed3159d408b700d693f3fbe2ff3bdcd0f30663eb"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": [
    "4ce42b3334b202dd712471c2a25fbbd1f50635fc71ba24f1daae840d3213bdee",
    "550cc8468da3742f3592b48571e55ad34160d3ecbf65c49b6883cbf5b5647239",
    "fcef2ed9abf730d966c322103519af1add4dce4edc7295859fd5bb97d627e0a1"
  ],
  "error": null,
  "id": "curltest"
}
```

## agreementresolve

**agreementresolve disputetxid claimantpayout (resolutionmemo)**

The `agreementresolve` method creates an agreement dispute resolution transaction and returns the raw hex.

The transaction sends the entire deposit to the chosen pubkey and retrieves the arbitrator fee from the dispute transaction, sending it to the arbitrator's wallet. This transaction will permanently close the agreement.

This transaction will split the agreement deposit according to the specified `claimantpayout` amount, with the specified `claimantpayout` value (if above 0) being paid out to the claimant’s wallet, and the remainder of the deposit (if any) being paid out to the defendant’s wallet.

Only available to the arbitrator of the `agreementtxid` which is referenced by the specified `disputetxid`.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid` identifying the agreement dispute resolution transaction.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| disputetxid | (string) | Transaction id of the dispute to resolve. |
| claimantpayout | (number) | The amount of coins to send to the claimant, sourced from the deposit of the agreement referenced by the specified dispute. If the amount is not equal to the stored agreement deposit amount, the remainder of the deposit will be paid out to the defendant. |
| resolutionmemo | (string, optional) | A store of arbitrary data for the dispute resolution. This field can hold up to 2048 characters. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type“ | (string) | the type of transaction that will be broadcasted. For `agreementresolve`, the type will always be `"dispute_resolve"` |
| “signing\_pubkey“ | (string) | the pubkey signing the dispute resolution transaction (in this case, the arbitrator of the agreement) |
| “reference\_dispute“ | (string) | the ID of the dispute being resolved |
| “reference\_agreement“ | (string) | the ID of the agreement being disputed |
| “claimant\_payout“ | (number) | the recorded amount that will be sent to the claimant |
| “defendant\_payout“ | (number) | the recorded amount that will be sent to the defendant |
| “resolution\_memo“ | (string) | the recorded arbitrary data store of the dispute resolution |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementresolve 61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6 1 "test_memo"
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f8903d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81405cf6acb42113a3c9ba8e631a3ea0f23c6f5f9487f995b4924a501c04b3c737b62707bcf3f7fec3f7078b826fad2e47fccd2254dd3cc549aee22fe925bbfb1882a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff7624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3010000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140cbece6f0db91d456f6b5ae076bcd0480bf1df9d0cecf824f8ca76631c9efdfe0111769a92ae55164bac838dd4c3b65d632688f44e05bab0c47fe08bb34f8655da100af038001a7a10001ffffffff0cc5566b4e96e19563e6b240178198572a96b16c257c3716ca331aa391ab2caf0100000049483045022100a74a16de2ad19bd5a7e8ed9aae77950e107eff97efbdaf830994966898a66bdf02206ed78b93c444cda2096b9398fcff308e73c4869c84eedf00212e52283619ae3a01ffffffff0400e1f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00e9a435000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac904467f8e8000000232103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88ac0000000000000000586a4c55a772017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100e1f5050000000009746573745f6d656d6f00000000810100000000000000000000000000",
  "type": "dispute_resolve",
  "signing_pubkey": "03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88",
  "reference_dispute": "61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6",
  "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
  "claimant_payout": 1.00000000,
  "defendant_payout": 9.00000000,
  "resolution_memo": "test_memo",
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementresolve", "params":["61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6", "1", "test_memo"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f8903d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81405cf6acb42113a3c9ba8e631a3ea0f23c6f5f9487f995b4924a501c04b3c737b62707bcf3f7fec3f7078b826fad2e47fccd2254dd3cc549aee22fe925bbfb1882a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff7624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3010000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140cbece6f0db91d456f6b5ae076bcd0480bf1df9d0cecf824f8ca76631c9efdfe0111769a92ae55164bac838dd4c3b65d632688f44e05bab0c47fe08bb34f8655da100af038001a7a10001ffffffff0cc5566b4e96e19563e6b240178198572a96b16c257c3716ca331aa391ab2caf0100000049483045022100a74a16de2ad19bd5a7e8ed9aae77950e107eff97efbdaf830994966898a66bdf02206ed78b93c444cda2096b9398fcff308e73c4869c84eedf00212e52283619ae3a01ffffffff0400e1f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00e9a435000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac904467f8e8000000232103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88ac0000000000000000586a4c55a772017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100e1f5050000000009746573745f6d656d6f00000000810100000000000000000000000000",
    "type": "dispute_resolve",
    "signing_pubkey": "03b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88",
    "reference_dispute": "61858c3ff3eec345c8ea0477094d9568e2bb68374045077f0317c55169a220d6",
    "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
    "claimant_payout": 1.00000000,
    "defendant_payout": 9.00000000,
    "resolution_memo": "test_memo",
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f8903d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81405cf6acb42113a3c9ba8e631a3ea0f23c6f5f9487f995b4924a501c04b3c737b62707bcf3f7fec3f7078b826fad2e47fccd2254dd3cc549aee22fe925bbfb1882a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff7624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3010000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140cbece6f0db91d456f6b5ae076bcd0480bf1df9d0cecf824f8ca76631c9efdfe0111769a92ae55164bac838dd4c3b65d632688f44e05bab0c47fe08bb34f8655da100af038001a7a10001ffffffff0cc5566b4e96e19563e6b240178198572a96b16c257c3716ca331aa391ab2caf0100000049483045022100a74a16de2ad19bd5a7e8ed9aae77950e107eff97efbdaf830994966898a66bdf02206ed78b93c444cda2096b9398fcff308e73c4869c84eedf00212e52283619ae3a01ffffffff0400e1f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00e9a435000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac904467f8e8000000232103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88ac0000000000000000586a4c55a772017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100e1f5050000000009746573745f6d656d6f00000000810100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
57632991b4472b368955ac33b1ffa5dfb5e3d53bb16c65d1cbcf7ad9a9b01548
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f8903d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81405cf6acb42113a3c9ba8e631a3ea0f23c6f5f9487f995b4924a501c04b3c737b62707bcf3f7fec3f7078b826fad2e47fccd2254dd3cc549aee22fe925bbfb1882a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffff7624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3010000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140cbece6f0db91d456f6b5ae076bcd0480bf1df9d0cecf824f8ca76631c9efdfe0111769a92ae55164bac838dd4c3b65d632688f44e05bab0c47fe08bb34f8655da100af038001a7a10001ffffffff0cc5566b4e96e19563e6b240178198572a96b16c257c3716ca331aa391ab2caf0100000049483045022100a74a16de2ad19bd5a7e8ed9aae77950e107eff97efbdaf830994966898a66bdf02206ed78b93c444cda2096b9398fcff308e73c4869c84eedf00212e52283619ae3a01ffffffff0400e1f50500000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac00e9a435000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac904467f8e8000000232103b863c3abc42d804d78e6815d6d628740bc411a92994fd98e615b0a8317364e88ac0000000000000000586a4c55a772017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d620a26951c517037f0745403768bbe268954d097704eac845c3eef33f8c856100e1f5050000000009746573745f6d656d6f00000000810100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "57632991b4472b368955ac33b1ffa5dfb5e3d53bb16c65d1cbcf7ad9a9b01548",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `txid` that identifies the dispute resolution transaction.

## agreementstopdispute

**agreementstopdispute disputetxid (cancelmemo)**

The `agreementstopdispute` method creates an agreement dispute cancellation transaction and returns the raw hex.

The transaction cancels the specified dispute transaction, redeeming the dispute fee to the sender of the cancellation transaction. This transaction will place the agreement out of suspension, allowing it to be amended or closed again. However, subsequent disputes will suspend the agreement again.

Only available to the claimant of the initial dispute and the arbitrator of the `agreementtxid` which is referenced by the specified `disputetxid`.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid` identifying the agreement dispute resolution transaction.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| disputetxid | (string) | Transaction id of the dispute to cancel. |
| cancelmemo | (string, optional) | A store of arbitrary data for the dispute cancellation. This field can hold up to 2048 characters. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type“ | (string) | the type of transaction that will be broadcasted. For `agreementstopdispute`, the type will always be `"dispute_cancel"` |
| “signing\_pubkey“ | (string) | the pubkey signing the dispute cancellation transaction |
| “reference\_dispute“ | (string) | the ID of the dispute being resolved |
| “reference\_agreement“ | (string) | the ID of the agreement being disputed |
| “cancel\_memo“ | (string) | the recorded arbitrary data store of the dispute cancellation |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementstopdispute 97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9 "test_memo"
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f8902d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e99700000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81407cc78c00f5dfdd53e998aba77126bcb607bbab7f7eb9d1400d4f227ec75c916f05b2bae4f12ba4159313adbc31b29a31823dab1e296ed37a53f5ce26c106e266a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffffd29381b69e33777f169ccf8d7d5159b4ec4d72c01cc8c05e988e0d2e34f020890100000049483045022100f98d5e804788e66977f12593bf1e4edc449a9dc6dc54b564a0b8bb9d54e19d5502201f41cdd7239089aeb2d27387f23a8397a115bf8405070e94824bbabd597953ba01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc40ede90b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000726a4c6fa778017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e9972102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29209746573745f6d656d6f000000007f0100000000000000000000000000",
  "type": "dispute_cancel",
  "signing_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
  "reference_dispute": "97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9",
  "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
  "cancel_memo": "test_memo",
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementstopdispute", "params":["97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9", "test_memo"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f8902d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e99700000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81407cc78c00f5dfdd53e998aba77126bcb607bbab7f7eb9d1400d4f227ec75c916f05b2bae4f12ba4159313adbc31b29a31823dab1e296ed37a53f5ce26c106e266a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffffd29381b69e33777f169ccf8d7d5159b4ec4d72c01cc8c05e988e0d2e34f020890100000049483045022100f98d5e804788e66977f12593bf1e4edc449a9dc6dc54b564a0b8bb9d54e19d5502201f41cdd7239089aeb2d27387f23a8397a115bf8405070e94824bbabd597953ba01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc40ede90b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000726a4c6fa778017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e9972102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29209746573745f6d656d6f000000007f0100000000000000000000000000",
    "type": "dispute_cancel",
    "signing_pubkey": "02a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292",
    "reference_dispute": "97e965cbbeb92eeba974b83bae78812afb26e7691701619f248ae7a42ab5ffd9",
    "reference_agreement": "c36a84caa8173aaa5c5cb701374f4ea6448cdde746d70c28948b47b07a432476",
    "cancel_memo": "test_memo",
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f8902d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e99700000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81407cc78c00f5dfdd53e998aba77126bcb607bbab7f7eb9d1400d4f227ec75c916f05b2bae4f12ba4159313adbc31b29a31823dab1e296ed37a53f5ce26c106e266a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffffd29381b69e33777f169ccf8d7d5159b4ec4d72c01cc8c05e988e0d2e34f020890100000049483045022100f98d5e804788e66977f12593bf1e4edc449a9dc6dc54b564a0b8bb9d54e19d5502201f41cdd7239089aeb2d27387f23a8397a115bf8405070e94824bbabd597953ba01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc40ede90b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000726a4c6fa778017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e9972102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29209746573745f6d656d6f000000007f0100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
eef43fa0d95539c1e509249fa219bf6f0fa1e1c4d32399f9bbe0f44bb8512c00
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f8902d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e99700000000a74ca5a281a1a0819ca28194a067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e81407cc78c00f5dfdd53e998aba77126bcb607bbab7f7eb9d1400d4f227ec75c916f05b2bae4f12ba4159313adbc31b29a31823dab1e296ed37a53f5ce26c106e266a129a527802053470b7198fe5cf28181196b1838b654b7e66d86f0d60fe09ff0defe5d6535d38103020000af038001a7a10001ffffffffd29381b69e33777f169ccf8d7d5159b4ec4d72c01cc8c05e988e0d2e34f020890100000049483045022100f98d5e804788e66977f12593bf1e4edc449a9dc6dc54b564a0b8bb9d54e19d5502201f41cdd7239089aeb2d27387f23a8397a115bf8405070e94824bbabd597953ba01ffffffff031027000000000000403e4da23ba00aa003800102af038001a7a12da22b802055bc979697849ca20be48dbc87da14d51aeb7c08cdd55a236f6a68393324dd30810302080082020204cc40ede90b00000000232102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce292ac0000000000000000726a4c6fa778017624437ab0478b94280cd746e7dd8c44a64e4f3701b75c5caa3a17a8ca846ac3d9ffb52aa4e78a249f61011769e726fb2a8178ae3bb874a9eb2eb9becb65e9972102a8e7d1681fc5b21337d9afc0d325d245bec91e97d5e548886555d5b436bce29209746573745f6d656d6f000000007f0100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "eef43fa0d95539c1e509249fa219bf6f0fa1e1c4d32399f9bbe0f44bb8512c00",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `txid` that identifies the dispute cancellation transaction.

## agreementstopoffer

**agreementstopoffer offertxid (cancelmemo)**

The `agreementstopoffer` method creates a offer closure transaction and returns the raw hex. The creator of this transaction must be either the creator or recipient of the offer being closed for this RPC to be executed successfully.

If the specified offer has the `AOF_NOCANCEL` flag set, the offer's sender will not be able to create an offer closure transaction for it.

The method returns a hex value which must then be broadcast using the [sendrawtransaction](https://docs.komodoplatform.com/basic-docs/smart-chains/smart-chain-api/rawtransactions.html#sendrawtransaction) method.

The `sendrawtransaction` method will then return a `txid` identifying the resulting offer closure transaction. When this `txid` is successfully confirmed, the specified `offertxid` will no longer be acceptable using the `agreementaccept` method by anyone.

### Arguments

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| offertxid | (string) | Transaction id of the offer to cancel. |
| cancelmemo | (string, optional) | A store of arbitrary data for the offer cancellation. This field can hold up to 2048 characters. |

### Response

|     |     |     |
| --- | --- | --- |
| Name | Type | Description |
| "hex" | (string) | the hex value to be broadcasted |
| “type“ | (string) | the type of transaction that will be broadcasted. For `agreementstopoffer`, the type will always be `"cancel_offer"` |
| “offer\_txid“ | (string) | the ID of the offer being cancelled |
| “cancelling\_pubkey“ | (string) | the pubkey signing the offer cancellation transaction |
| “cancel\_memo“ | (string) | the recorded arbitrary data store of the offer cancellation |
| "result" | (string) | whether the command executed successfully |

#### 📌 Examples

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD agreementstopoffer 1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "hex": "0400008085202f890225e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae31664230410000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140bf4af08107d613f017bcae0c1a6126c1daf2fa888040796437a7a43122ddd9eb22ac81cd1b3bf41db009b83762874a8117b618629950bfc0f1acac9accb00bbca100af038001a7a10001ffffffff129c63271d60fca758334f2bd6496ab6b0dedf279f4fd10a88be6063a8a442d60000000049483045022100d5f2a4b9a50d46a57d399fec877991868c8dcaecd1e011cbbd20a7935fee850a02206c6165cdf08c9b7449d0e5e073f1d320bc7a7e0586d6596141945a3395882f3c01ffffffff0210270000000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000486a46a7730125e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae3166423041021037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390000000000790100000000000000000000000000",
  "type": "cancel_offer",
  "offer_txid": "1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025",
  "cancelling_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
  "cancel_memo": "",
  "result": "success"
}
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"agreementstopoffer", "params":["1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": {
    "hex": "0400008085202f890225e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae31664230410000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140bf4af08107d613f017bcae0c1a6126c1daf2fa888040796437a7a43122ddd9eb22ac81cd1b3bf41db009b83762874a8117b618629950bfc0f1acac9accb00bbca100af038001a7a10001ffffffff129c63271d60fca758334f2bd6496ab6b0dedf279f4fd10a88be6063a8a442d60000000049483045022100d5f2a4b9a50d46a57d399fec877991868c8dcaecd1e011cbbd20a7935fee850a02206c6165cdf08c9b7449d0e5e073f1d320bc7a7e0586d6596141945a3395882f3c01ffffffff0210270000000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000486a46a7730125e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae3166423041021037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390000000000790100000000000000000000000000",
    "type": "cancel_offer",
    "offer_txid": "1004236416e3fa01c7a41db6a8acd9572756fd252dddb8509bc8b66be661e025",
    "cancelling_pubkey": "037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039",
    "cancel_memo": "",
    "result": "success"
  },
  "error": null,
  "id": "curltest"
}
```

Broadcasting the hex:

Command (`komodo-cli`):

```
./komodo-cli -ac_name=HELLOWORLD sendrawtransaction 0400008085202f890225e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae31664230410000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140bf4af08107d613f017bcae0c1a6126c1daf2fa888040796437a7a43122ddd9eb22ac81cd1b3bf41db009b83762874a8117b618629950bfc0f1acac9accb00bbca100af038001a7a10001ffffffff129c63271d60fca758334f2bd6496ab6b0dedf279f4fd10a88be6063a8a442d60000000049483045022100d5f2a4b9a50d46a57d399fec877991868c8dcaecd1e011cbbd20a7935fee850a02206c6165cdf08c9b7449d0e5e073f1d320bc7a7e0586d6596141945a3395882f3c01ffffffff0210270000000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000486a46a7730125e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae3166423041021037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390000000000790100000000000000000000000000
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
5e10e8fce0fefe9f0aeba700260acd37e6ef895a5e4ddcee608c3cee2aec08c3
```

You can find your `rpcuser`, `rpcpassword`, and `rpcport` in the coin's .conf file.

Command (`curl`):

```
curl --user $rpcuser:$rpcpassword --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method":"sendrawtransaction", "params":["0400008085202f890225e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae31664230410000000007b4c79a276a072a26ba067a56580210291ca39fe72f5d0f6a65933239ca7fc608dab04eed3428ba7f425256811ddd07e8140bf4af08107d613f017bcae0c1a6126c1daf2fa888040796437a7a43122ddd9eb22ac81cd1b3bf41db009b83762874a8117b618629950bfc0f1acac9accb00bbca100af038001a7a10001ffffffff129c63271d60fca758334f2bd6496ab6b0dedf279f4fd10a88be6063a8a442d60000000049483045022100d5f2a4b9a50d46a57d399fec877991868c8dcaecd1e011cbbd20a7935fee850a02206c6165cdf08c9b7449d0e5e073f1d320bc7a7e0586d6596141945a3395882f3c01ffffffff0210270000000000002321037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b50729039ac0000000000000000486a46a7730125e061e66bb6c89b50b8dd2d25fd562757d9aca8b61da4c701fae3166423041021037406ae359483882b0234c71a9095037918e03262efe41ee11cc0839b507290390000000000790100000000000000000000000000"]}' -H 'content-type: text/plain;' http://127.0.0.1:$rpcport/
```

![](https://vleppo.atlassian.net/wiki/images/icons/grey_arrow_down.png)Show Response

```
{
  "result": "5e10e8fce0fefe9f0aeba700260acd37e6ef895a5e4ddcee608c3cee2aec08c3",
  "error": null,
  "id": "curltest"
}
```

The returned string is the `txid` that identifies the offer closure transaction.

* * *