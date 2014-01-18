### Table of Contents
1. [Overview](#Overview)<br />
2. [Extension Requests](#ExtensionRequests)<br />
2.1. [Extension Request Overview](#ExtensionRequestOverview)<br />
2.2. [Extension Request Details](#ExtensionRequestDetails)<br />
3. [Notifications](#Notifications)<br />
3.1. [Notification Overview](#NotificationOverview)<br />
3.2. [Notification Details](#NotificationDetails)<br />
4. [Example Go Applications](#ExampleGoApplications)<br />
4.1. [Rescan and blockconnected](#RescanAndBlockconnected)<br />

<a name="Overview" />
### 1. Overview
In addition to [legacy RPC](https://github.com/conformal/btcd/wiki/JSON-RPC-API) using HTTP POST, btcd provides additional support for RPC over websockets.  Websockets are the preferred transport for btcd RPC and are used by applications such as [btcwallet](https://github.com/conformal/btcwallet) for inter-process communication with btcd.

btcd websocket RPC, like legacy RPC, is performed using requests and responses following the [JSON-RPC specification](http://json-rpc.org/wiki/specification).  All implemented legacy RPC requests are also available for use by websocket connections, with the only difference being that all requests and responses are sent asynchronously.  Please reference the [JSON-RPC API](JSON RPC API) for documentation on btcd legacy command support.

In addition to the legacy API, an extension API has been developed that is exclusive to clients using websockets.  In its current state, this API attempts to cover features found missing in the legacy API during the development of [btcwallet](https://github.com/conformal/btcwallet).

The extension API should be considered a work in progress, incomplete, and susceptible to changes (both additions and removals).

<a name="ExtensionRequests" />
### 2. Extension Requests

<a name="ExtensionRequestOverview" />
**2.1 Extension Request Overview**<br />

The following is an overview of the RPC extension requests available to websocket connections.  Click the method name for further details such as parameter and return information.

|#|Method|Description|
|---|------|-----------|
|1|[getbestblock](#getbestblock)|Get block height and hash of best block in the main chain.|
|2|[getcurrentnet](#getcurrentnet)|Get bitcoin network btcd is running on.|
|3|[notifyblocks](#notifyblocks)|Send notifications when a block is connected or disconnected from the best chain.|
|4|[notifynewtxs](#notifynewtxs)|Send notifications when a txout spends to an address.|
|5|[notifyspent](#notifyspent)|Send notification when a txout is spent.|
|6|[rescan](#rescan)|Rescan blockchain for transactions to addresses.|

<a name="ExtensionRequestDetails" />
**2.2 Extension Request Details**<br />

<a name="getbestblock"/>

|   |   |
|---|---|
|Method|getbestblock|
|Parameters|None|
|Description|Get block height and hash of best block in the main chain.|
|Returns|`{ (json object)`<br />&nbsp;`"hash": "data",  (string) the hex-encoded bytes of the best block hash`<br />&nbsp;`"height": n (numeric) the block height of the best block`<br />`}`|
[Return to Request Overview](#ExtensionRequestOverview)<br />

***

<a name="getcurrentnet"/>

|   |   |
|---|---|
|Method|getcurrentnet|
|Parameters|None|
|Description|Get bitcoin network btcd is running on.|
|Returns|numeric|
|Example Return|`3652501241` (mainnet)<br />`118034699` (testnet3)|
[Return to Request Overview](#ExtensionRequestOverview)<br />

***

<a name="notifyblocks"/>

|   |   |
|---|---|
|Method|notifyblocks|
|Notification|[blockconnected](#blockconnected) and [blockdisconnected](#blockdisconnected)|
|Parameters|None|
|Description|Request notifications for whenever a block is connected or disconnected from the main (best) chain.|
|Returns|Nothing|
[Return to Request Overview](#ExtensionRequestOverview)<br />

***

<a name="notifynewtxs"/>

|   |   |
|---|---|
|Method|notifynewtxs|
|Notification|[processedtx](#processedtx)|
|Parameters|1. Addresses (JSON array, required)<br />&nbsp;`[ (json array of strings)`<br />&nbsp;&nbsp;`"bitcoinaddress", (string) the bitcoin address`<br />&nbsp;&nbsp;`...`<br />&nbsp;`]`|
|Description|Send a processedtx notification when a mempool or attached block transaction's txout spends to any number of addresses.|
|Returns|Nothing|
[Return to Request Overview](#ExtensionRequestOverview)<br />

***

<a name="notifyspent"/>

|   |   |
|---|---|
|Method|notifyspent|
|Notification|[txspent](#txspent)|
|Parameters|1. Txid (string, required) the hex-encoded bytes of the outpoint transaction hash<br />2. Index (numeric, required) the txout index of the outpoint|
|Description|Send a txspent notification when a block is attached with a transaction that spends a given outpoint.|
|Returns|Nothing|
[Return to Request Overview](#ExtensionRequestOverview)<br />

***

<a name="rescan"/>

|   |   |
|---|---|
|Method|rescan|
|Notification|[processedtx](#processedtx)|
|Parameters|1. BeginBlock (numeric, required) block height to begin rescanning from<br />2. Addresses (JSON object, required)<br />&nbsp;`{ (JSON object)`<br />&nbsp;&nbsp;`"bitcoinaddress": null,`<br />&nbsp;&nbsp;`...`<br />&nbsp;`}`<br />3. EndBlock (numeric, option) height of final block to rescan|
|Description|Rescan blockchain for transactions to addresses, starting at block height BeginBlock and ending at height EndBlock.  If EndBlock is omitted, the rescan continues through the best block in the main chain.  Rescan results are sent as processedtx notifications.  This call returns once the rescan completes.|
|Returns|Nothing|
[Return to Request Overview](#ExtensionRequestOverview)<br />

<a name="Notifications" />
### 3. Notifications

btcd uses standard JSON-RPC notifications to notify clients of changes, rather than requiring clients to poll btcd for updates.  JSON-RPC notifications are a subset of requests, but do not contain an ID.  The notification type is categorized by the `method` field, and additional details are sent as a JSON array in the `params` field.

<a name="NotificationOverview" />
**3.1 Notification Overview**<br />

The following is an overview of the JSON-RPC notifications used for websocket connections.  Click the method name for further details of the context(s) in which they are sent and their parameters.

|#|Method|Description|
|---|------|-----------|
|1|[blockconnected](#blockconnected)|Block connected to the main chain.|
|2|[blockdisconnected](#blockdisconnected)|Block disconnected from the main chain.|
|3|[processedtx](#processedtx)|Processed a transaction output spending to a wallet address.|
|4|[txmined](#txmined)|Processed a block containing a transaction sent from a wallet.|
|5|[txspent](#txspent)|Processed a block containing a transaction that spends a requested outpoint.|

<a name="NotificationDetails" />
**3.2 Notification Details**<br />

<a name="blockconnected"/>

|   |   |
|---|---|
|Method|blockconnected|
|Request|[notifyblocks](#notifyblocks)|
|Parameters|1. BlockHash (string) hex-encoded bytes of the attached block hash<br />2. BlockHeight (numeric) height of the attached block|
|Description|Notifies when a block has been added to the main chain.  Notification is sent to all connected clients.|
|Example|Example blockconnected notification for mainnet block 280330 (newlines added for readability):<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "blockconnected",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"000000000000000004cbdfe387f4df44b914e464ca79838a8ab777b3214dbffd",`<br />&nbsp;&nbsp;&nbsp;`280330`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`|
[Return to Notification Overview](#NotificationOverview)<br />

***

<a name="blockdisconnected"/>

|   |   |
|---|---|
|Method|blockdisconnected|
|Request|[notifyblocks](#notifyblocks)|
|Parameters|1. BlockHash (string) hex-encoded bytes of the disconnected block hash<br />2. BlockHeight (numeric) height of the disconnected block|
|Description|Notifies when a block has been removed from the main chain.  Notification is sent to all connected clients.|
|Example|Example blockdisconnected notification for mainnet block 280330 (newlines added for readability):<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "blockdisconnected",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"000000000000000004cbdfe387f4df44b914e464ca79838a8ab777b3214dbffd",`<br />&nbsp;&nbsp;&nbsp;`280330`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`|
[Return to Notification Overview](#NotificationOverview)<br />

***

<a name="processedtx"/>

|   |   |
|---|---|
|Method|processedtx|
|Request|[rescan](#rescan) or [notifynewtxs](#notifynewtxs)|
|Parameters|1. Receiver (string) address the txout spends to<br />2. Amount (numeric) amount spent by the txout, calculated in satoshis<br />3. TxID (string) hex-encoded bytes of the transaction hash<br />4. TxOutIndex (numeric) index of the transaction output<br />5. PkScript (string) hex-encoded bytes of the txout's pubkey script<br />6. BlockHash (string) hex-encoded bytes of the block hash this transaction output appears in<br />7. BlockHeight (numeric) block height of block this transaction output appears in<br />8. BlockIndex (numeric) transaction index for block this transaction output appears in<br />9. BlockTime (numeric) unix time of block this transaction output appears in<br />10. Spent (boolean) whether this transaction output is currently spent by another validated transaction|
|Description|Notifies a client when a transaction is processed that outputs to a requested address.  One processedtx notification is sent per transaction output.  If a transaction is processed without belonging in a block (for example, accepting a transaction to the btcd mempool) all Block* parameters will be set to their zero values, except for BlockHeight which is set to -1.|
|Example|Example processedtx notification for mainnet transaction 61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad when processed by mempool (newlines added for readability):<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "processedtx",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"17XhEvq9Nahdj7Xe1nv6oRe1tEmaHUuynH",`<br />&nbsp;&nbsp;&nbsp;`10000000,`<br />&nbsp;&nbsp;&nbsp;`"61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad",`<br />&nbsp;&nbsp;&nbsp;`0,`<br />&nbsp;&nbsp;&nbsp;`"76a914479ed307831d0ac19ebc5f63de7d5f1a430ddb9d88ac",`<br />&nbsp;&nbsp;&nbsp;`"",`<br />&nbsp;&nbsp;&nbsp;`-1,`<br />&nbsp;&nbsp;&nbsp;`0,`<br />&nbsp;&nbsp;&nbsp;`0,`<br />&nbsp;&nbsp;&nbsp;`false`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`<br />The processedtx notification for the same txout, after the transaction was mined into block 276425:<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "processedtx",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"17XhEvq9Nahdj7Xe1nv6oRe1tEmaHUuynH",`<br />&nbsp;&nbsp;&nbsp;`10000000,`<br />&nbsp;&nbsp;&nbsp;`"61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad",`<br />&nbsp;&nbsp;&nbsp;`0,`<br />&nbsp;&nbsp;&nbsp;`"76a914479ed307831d0ac19ebc5f63de7d5f1a430ddb9d88ac",`<br />&nbsp;&nbsp;&nbsp;`"000000000000000325474bb799b9e591f965ca4461b72cb7012b808db92bb2fc",`<br/>&nbsp;&nbsp;&nbsp;`276425,`<br />&nbsp;&nbsp;&nbsp;`684,`<br />&nbsp;&nbsp;&nbsp;`1387737310,`<br />&nbsp;&nbsp;&nbsp;`false`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`|
[Return to Notification Overview](#NotificationOverview)<br />

***

<a name="txmined"/>

|   |   |
|---|---|
|Method|txmined|
|Request|[sendrawtransaction](https://github.com/conformal/btcd/wiki/JSON-RPC-API#wiki-sendrawtransaction)|
|Parameters|1. TxID (string) hex-encoded bytes of the transaction hash<br />2. BlockHash (string) hex-encoded bytes of the block hash this transaction appears in<br />3. BlockHeight (numeric) block height of block this transaction appears in<br />4. BlockTime (numeric) unix time of block this transaction appears in<br />5. Index (numeric) transaction index for block this transaction appears in|
|Description|Notifies a client after a transaction sent with the `sendrawtransaction` standard RPC request is mined into a block and attached to the main chain.|
|Example|Example txmined notification for mainnet transaction 61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad after being mined into block 276425 (newlines added for readability):<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "txmined",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad",`<br />&nbsp;&nbsp;&nbsp;`"000000000000000325474bb799b9e591f965ca4461b72cb7012b808db92bb2fc",`<br />&nbsp;&nbsp;&nbsp;`276425,`<br />&nbsp;&nbsp;&nbsp;`1387737310,`<br />&nbsp;&nbsp;&nbsp;`684`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`|
[Return to Notification Overview](#NotificationOverview)<br />

***

<a name="txspent"/>

|   |   |
|---|---|
|Method|txspent|
|Request|[notifyspent](#notifyspent)|
|Parameters|1. TxID (string) hex-encoded bytes of the transaction hash of the spent outpoint<br />2. TxOutIndex (numeric) transaction output index of the spent outpoint.<br />3. SpendingTx (string) hex-encoded bytes of the txid of the transaction spending this outpoint|
|Description|Notifies a client when an outpoint requested with a notifyspent request is spent by a transaction appearing in a block connected to the main chain.|
|Example|Example txspent notification for mainnet outpoint 61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad:0 after being spent by transaction 4ad0c16ac973ff675dec1f3e5f1273f1c45be2a63554343f21b70240a1e43ece (newlines added for readability):<br />`{`<br />&nbsp;`"jsonrpc": "1.0",`<br />&nbsp;`"method": "txspent",`<br />&nbsp;`"params":`<br />&nbsp;&nbsp;`[`<br />&nbsp;&nbsp;&nbsp;`"61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad",`<br />&nbsp;&nbsp;&nbsp;`0,`<br />&nbsp;&nbsp;&nbsp;`"4ad0c16ac973ff675dec1f3e5f1273f1c45be2a63554343f21b70240a1e43ece"`<br />&nbsp;&nbsp;`],`<br />&nbsp;`"id": null`<br />`}`|
[Return to Notification Overview](#NotificationOverview)<br />

<a name="ExampleGoApplications" />
### 4. Example Go Applications

<a name="RescanAndBlockconnected" />
**Rescan and notifyblocks**</br>

The following Go application shows how to open a btcd websocket connection and send/receive messages to/from btcd.  Notifications are requested for connected and disconnected blocks, and a rescan request is created for a single address.  Notification handlers are set up for the processedtx (sent as a rescan result), blockconnected, and blockdisconnected notifications.

```Go
package main

import (
	"code.google.com/p/go.net/websocket"
	"crypto/tls"
	"crypto/x509"
	"encoding/base64"
	"fmt"
	"github.com/conformal/btcjson"
	"github.com/conformal/btcws"
	"io/ioutil"
	"log"
)

func main() {
	// Read certificates for TLS connection.
	certs, err := ioutil.ReadFile("/path/to/btcd/appdata/rpc.cert")
	if err != nil {
		log.Fatal(err)
	}

	// Open websocket connection to mainnet btcd.
	ws, err := BtcdWS("localhost:8334", certs, "user", "pass")
	if err != nil {
		log.Fatal(err)
	}

	// Receive replies/notifications from btcd and send across
	// a channel to handle from another goroutine.
	marshaledReplies := make(chan string)
	go func() {
		for {
			var s string
			err := websocket.Message.Receive(ws, &s)
			if err != nil {
				log.Fatalf("cannot receive btcd message: %v", err)
			}

			marshaledReplies <- s
		}
	}()

	// Send commands received from a channel to btcd.
	sendCmd := make(chan btcjson.Cmd)
	go func() {
		for cmd := range sendCmd {
			mcmd, err := cmd.MarshalJSON()
			if err != nil {
				log.Printf("cannot marshal request: %v", err)
				continue
			}
			err = websocket.Message.Send(ws, mcmd)
			if err != nil {
				log.Printf("cannot send request: %v", err)
				continue
			}
			log.Printf("sent %v request with id %v\n", cmd.Method(), cmd.Id())
		}
	}()

	// Marshal and send a request for blockconnected and blockdisconnected
	// notifications.
	blockCmd := btcws.NewNotifyBlocksCmd(0)
	sendCmd <- blockCmd

	// Marshal and send a rescan request (starting at block height 276000)
	// for a single address.
	addrs := map[string]struct{}{
		"17XhEvq9Nahdj7Xe1nv6oRe1tEmaHUuynH": struct{}{},
	}
	rescanCmd, err := btcws.NewRescanCmd(1, 276000, addrs)
	if err == nil {
		sendCmd <- rescanCmd
	}

	// Wait for and handle btcd notifications.
	for {
		reply := <-marshaledReplies

		// Try unmarshaling as a notification.  btcjson.Cmds
		// with no IDs are notifications.
		if n, err := btcjson.ParseMarshaledCmd([]byte(reply)); err == nil {
			if n.Id() != nil {
				log.Printf("received a request")
				continue
			}
			switch cn := n.(type) {
			case *btcws.BlockConnectedNtfn:
				log.Printf("block %v (height %v) connected to chain", cn.Hash, cn.Height)

			case *btcws.BlockDisconnectedNtfn:
				log.Printf("block %v (height %v) disconnected from chain", cn.Hash, cn.Height)

			case *btcws.ProcessedTxNtfn: // from a rescan request
				log.Printf("rescanned block %v includes outpoint %v:%v to %v",
					cn.BlockHash, cn.TxID, cn.TxOutIndex, cn.Receiver)
			}
		}

		// Should be a response.  Real code would unmashal as one,
		// check the id, and pass to a handler specific for the
		// expected result.
	}
}

// BtcdWS opens a websocket connection to a btcd instance.
func BtcdWS(connect string, certificates []byte, user, pass string) (*websocket.Conn, error) {
	url := fmt.Sprintf("wss://%s/wallet", connect)
	config, err := websocket.NewConfig(url, "https://localhost/")
	if err != nil {
		return nil, err
	}

	// btcd uses a self-signed TLS certifiate which is used as the CA.
	pool := x509.NewCertPool()
	pool.AppendCertsFromPEM(certificates)
	config.TlsConfig = &tls.Config{
		RootCAs:    pool,
		MinVersion: tls.VersionTLS12,
	}

	// btcd requires basic authorization, so set the Authorization header.
	login := user + ":" + pass
	auth := "Basic " + base64.StdEncoding.EncodeToString([]byte(login))
	config.Header.Add("Authorization", auth)

	// Dial connection.
	return websocket.DialConfig(config)
}
```

Example output:

```
2014/01/17 17:21:17 sent notifyblocks request with id 0
2014/01/17 17:21:17 sent rescan request with id 1
2014/01/17 17:21:22 rescanned block 000000000000000325474bb799b9e591f965ca4461b72cb7012b808db92bb2fc includes outpoint 61d3696de4c888730cbe06b0ad8ecb6d72d6108e893895aa9bc067bd7eba3fad:0 to 17XhEvq9Nahdj7Xe1nv6oRe1tEmaHUuynH
2014/01/17 17:21:30 block 000000000000000048699651891a930f05f38df38dd01d4a196ed23a792345cc (height 281034) connected to chain
```