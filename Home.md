### Table of Contents
1. [About](#About)
2. [Getting Started](#GettingStarted)
    1. [Installation](#Installation)
        1. [Windows](#WindowsInstallation)
        2. [Linux/BSD/MacOSX/POSIX](#PosixInstallation)
    2. [Configuration](#Configuration)
    3. [Controlling and Querying btcd via btcctl](#BtcctlConfig)
    4. [Mining](#Mining)
3. [Help](#Help)
    1. [Startup](#Startup)
        1. [Using bootstrap.data](#BootstrapDat)
    2. [Network Configuration](#NetworkConfig)
    3. [Wallet](#Wallet)
4. [Contact](#Contact)
    1. [IRC](#ContactIRC)
    2. [Mailing Lists](#MailingLists)
5. [Developer Resources](#DeveloperResources)
    1. [Code Contribution Guidelines](#ContributionGuidelines)
    2. [Standard JSON-RPC Reference](#JSONRPCReference)
    3. [Websocket JSON-RPC Reference](#WebsocketReference)
    3. [Conformal Bitcoin-related Go Packages](#GoPackages)

<a name="About" />
### 1. About
btcd is a full node bitcoin implementation written in [Go](http://golang.org), licensed under the [copyfree](http://www.copyfree.org) ISC License.

This project is currently under active development and is in an Alpha state.

It currently properly downloads, validates, and serves the block chain using the exact rules (including bugs) for block acceptance as the reference implementation, [bitcoind](https://github.com/bitcoin/bitcoin).  We have taken great care to avoid btcd causing a fork to the block chain. It passes all of the '[official](https://github.com/TheBlueMatt/test-scripts/)' block acceptance tests.

It also properly relays newly mined blocks, maintains a transaction pool, and relays individual transactions that have not yet made it into a block. It ensures all individual transactions admitted to the pool follow the rules required into the block chain and also includes the vast majority of the more strict checks which filter transactions based on miner requirements ("standard" transactions).

One key difference between btcd and bitcoind is that btcd does NOT include wallet functionality and this was a very intentional design decision. See the [blog entry](https://blog.conformal.com/btcd-not-your-moms-bitcoin-daemon) for more details. This means you can't actually make or receive payments directly with btcd. That functionality is provided by the [btcwallet](https://github.com/conformal/btcwallet) and [btcgui](https://github.com/conformal/btcgui) projects which are both under active development.

<a name="GettingStarted" />
### 2. Getting Started

<a name="Installation" />
**2.1 Installation**<br />

The first step is to install btcd.  See one of the following sections for details on how to install on the supported operating systems.

<a name="WindowsInstallation" />
**2.1.1 Windows Installation**<br />

* Install the MSI available at: https://github.com/conformal/btcd/releases
* Launch btcd from the Start Menu

<a name="PosixInstallation" />
**2.1.2 Linux/BSD/MacOSX/POSIX Installation**<br />

* Install Go according to the installation instructions here: http://golang.org/doc/install
* Run the following command to ensure your Go version is at least version 1.2: `$ go version`
* Run the following command to obtain btcd, its dependencies, and install it: `$ go get github.com/conformal/btcd/...`<br />
    * To upgrade, run the following command: `$ go get -u github.com/conformal/btcd/...`
* Run btcd: `$ btcd`

<a name="Configuration" />
**2.2 Configuration**<br />

btcd has a number of [configuration](http://godoc.org/github.com/conformal/btcd) options, which can be viewed by running: `$ btcd --help`.

<a name="BtcctlConfig" />
**2.3 Controlling and Querying btcd via btcctl**<br />

btcctl is a command line utility that can be used to both control and query btcd via [RPC](http://www.wikipedia.org/wiki/Remote_procedure_call).
btcd does <strong>not</strong> enable its RPC server by default;  You must configure at minimum both an RPC username and password:

* btcd.conf configuration file
```
[Application Options]
rpcuser=myuser
rpcpass=SomeDecentp4ssw0rd
```
* btcctl.conf configuration file
```
[Application Options]
rpcuser=myuser
rpcpass=SomeDecentp4ssw0rd
```
For a list of available options, run: `$ btcctl --help`

<a name="Mining" />
**2.4 Mining**<br />
btcd currently only supports the `getwork` RPC call; `getblocktemplate` support is under development.<br />

**1. Add the payment addresses and pubkey to `btcd.conf` with the `getworkkey` option.**
```
[Application Options]
rpcuser=myuser
rpcpass=SomeDecentp4ssw0rd
getworkkey=02bbc4567df8ea6c0bc4107cd4582625a394c9e61978b0222798e39ac7f60495cc
getworkkey=020a8c88e27abb3665657943eb1c6dfd8334e76034d3cf072afb54c141699b541f
getworkkey=12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX
```
Pubkeys can be found by issuing a `validateaddress` request with `btcctl`.
```
$ btcctl --wallet validateaddress 1CAD1b2AzyzBsLyh5bZSG9P3zmo7FtJZVW
{
        "isvalid": true,
        "address": "1CAD1b2AzyzBsLyh5bZSG9P3zmo7FtJZVW",
        "ismine": true,
        "pubkey": "02bbc4567df8ea6c0bc4107cd4582625a394c9e61978b0222798e39ac7f60495cc",
        "iscompressed": true
}
```
**2. Add btcd's RPC TLS certificate to system Certificate Authority list.**<br />
`cgminer` uses [curl](http://curl.haxx.se/) to fetch data from the RPC server.  Since curl validates the certificate by default, we must install the `btcd` RPC certificate into the default system Certificate Authority list.<br />
<br />
**Ubuntu**<br />
1. Copy rpc.cert to /usr/share/ca-certificates: `# cp /home/user/.btcd/rpc.cert /usr/share/ca-certificates/btcd.crt`<br />
2. Add btcd.crt to /etc/ca-certificates.conf: `# echo btcd.crt >> /etc/ca-certificates.conf`<br />
3. Update the CA certificate list: `# update-ca-certificates`<br />
<br />
**3. Set your mining software url to use https.**
```
`$ cgminer -o https://127.0.0.1:8334 -u rpcuser -p rpcpassword`
```
<a name="Help" />
### 3. Help

<a name="Startup" />
**3.1 Startup**<br />

Typically btcd will run and start downloading the block chain with no extra configuration necessary, however, there is an optional method to use a `bootstrap.dat` file that may speed up the initial block chain download process.

<a name="BootstrapDat" />
**3.1.1 bootstrap.dat**<br />
* [Using bootstrap.dat](https://github.com/conformal/btcd/wiki/Using-bootstrap.dat)

<a name="NetworkConfig" />
**3.1.2 Network Configuration**<br />
* [What Ports Are Used by Default?](https://github.com/conformal/btcd/wiki/What-Ports-Are-Used-by-Default%3F)
* [How To Listen on Specific Interfaces](https://github.com/conformal/btcd/wiki/How-To-Listen-on-Specific-Interfaces)
* [Configuring btcd with Tor](https://github.com/conformal/btcd/wiki/Configuring-Tor)

<a name="Wallet" />
**3.1 Wallet**<br />

btcd was intentionally developed without an integrated wallet for security reasons.  Please see [btcwallet](https://github.com/conformal/btcwallet) for more information.

<a name="Contact" />
### 4. Contact

<a name="ContactIRC" />
**4.1 IRC**<br />
* [irc.conformal.com](irc://irc.conformal.com:+6697), port 6697, tls, channel #btcd

<a name="MailingLists" />
**4.2 Mailing Lists**<br />
* <a href="mailto:btcd+subscribe@opensource.conformal.com">btcd</a>: discussion of btcd and its packages.
* <a href="mailto:btcd-commits+subscribe@opensource.conformal.com">btcd-commits</a>: readonly mail-out of source code changes.

<a name="DeveloperResources" />
### 5. Developer Resources

<a name="ContributionGuidelines" />
* [Code Contribution Guidelines](https://github.com/conformal/btcd/wiki/Code-Contribution-Guidelines)
<a name="JSONRPCReference" />
* [Standard JSON-RPC Reference](https://github.com/conformal/btcd/wiki/JSON-RPC-API)
    * [Standard RPC Examples](https://github.com/conformal/btcd/wiki/JSON-RPC-API#ExampleGoApp)
<a name="WebsocketReference" />
* [Websocket JSON-RPC Reference](https://github.com/conformal/btcd/wiki/Websocket-JSON-RPC-API)
    * [Websocket RPC Examples](https://github.com/conformal/btcd/wiki/Websocket-JSON-RPC-API#ExampleGoApplications)
<a name="GoPackages" />
* Conformal Bitcoin-related Go Packages:
    * [btcjson](https://github.com/conformal/btcjson) - Provides an extensive API for controlling and communicating with the client using JSON-RPC calls
    * [btcws](https://github.com/conformal/btcws) - Custom types for btcd websocket extension commands (registers the extension commands with [btcjson](https://github.com/conformal/btcjson))
    * [btcwire](https://github.com/conformal/btcwire) - Implements the bitcoin wire protocol
    * [btcchain](https://github.com/conformal/btcchain) - Implements Bitcoin block handling and chain selection rules
    * [btcscript](https://github.com/conformal/btcscript) - Implements the Bitcoin transaction scripting language
    * [btcec](https://github.com/conformal/btcec) - Implements support for the elliptic curve cryptographic functions needed for the Bitcoin scripts
    * [btcdb](https://github.com/conformal/btcdb) - Provides a database interface for the Bitcoin block chain
    * [btcutil](https://github.com/conformal/btcutil) - Provides Bitcoin-specific convenience functions and types