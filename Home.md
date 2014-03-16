### About
btcd is a full node bitcoin implementation written in [Go](http://golang.org), licensed under the [copyfree](http://www.copyfree.org) ISC License.

This project is currently under active development and is in an Alpha state.

It currently properly downloads, validates, and serves the block chain using the exact rules (including bugs) for block acceptance as the reference implementation, [bitcoind](https://github.com/bitcoin/bitcoin). We have taken great care to avoid btcd causing a fork to the block chain. It passes all of the '[official](https://github.com/TheBlueMatt/test-scripts)' block acceptance tests.

It also properly relays newly mined blocks, maintains a transaction pool, and relays individual transactions that have not yet made it into a block. It ensures all individual transactions admitted to the pool follow the rules required into the block chain and also includes the vast majority of the more strict checks which filter transactions based on miner requirements ("standard" transactions).

One key difference between btcd and bitcoind is that btcd does NOT include wallet functionality and this was a very intentional design decision. See the [blog entry](https://blog.conformal.com/btcd-not-your-moms-bitcoin-daemon) for more details. This means you can't actually make or receive payments directly with btcd. That functionality is provided by the [btcwallet](https://github.com/conformal/btcwallet) and [btcgui](https://github.com/conformal/btcgui) projects which are both under active development.

### Getting Started
#### Installation

**Windows**

1. Install the MSI available at: https://github.com/conformal/btcd/releases
2. Launch btcd from the Start Menu

**Linux/BSD/MacOSX/POSIX**

1. Install Go according to the installation instructions here: http://golang.org/doc/install
2. Run the following command to obtain btcd, its dependencies, and install it:<br />
   ``$ go get github.com/conformal/btcd/...``

   To upgrade, run the following command:<br />
    ``$ go get -u github.com/conformal/btcd/...``

3. Run btcd: ``$ btcd``

### Configuration

btcd has a number of configuration options, which can be viewed by running: ``$ btcd --help``

### Controlling and querying btcd via btcctl

btcctl is a command line utility that can be used to both control and query btcd via [RPC](http://www.wikipedia.org/wiki/Remote_procedure_call).
btcd does _not_ enable its RPC server by default;  You must configure at minimum both an RPC username and password:

* Command line
<pre>
$ btcd -u myuser -P SomeDecentp4ssw0rd
</pre>

* btcd.conf configuration file
<pre>
[Application Options]
rpcuser=myuser
rpcpass=SomeDecentp4ssw0rd
</pre>

* [Using boostrap.dat](https://github.com/conformal/btcd/wiki/Using-bootstrap.dat)

### Network Configuration
* [What Ports Are Used by Default?](https://github.com/conformal/btcd/wiki/What-Ports-Are-Used-by-Default%3F)
* [How To Listen on Specific Interfaces](https://github.com/conformal/btcd/wiki/How-To-Listen-on-Specific-Interfaces)
* [Configuring btcd with Tor](https://github.com/conformal/btcd/wiki/Configuring-Tor)
* More to come...

### Developer Resources
* [Code Contribution Guidelines](https://github.com/conformal/btcd/wiki/Code-Contribution-Guidelines)
* [Standard JSON-RPC Reference](https://github.com/conformal/btcd/wiki/JSON-RPC-API)
  * [RPC Examples](https://github.com/conformal/btcd/wiki/JSON-RPC-API#wiki-ExampleGoApp)
* [Websocket JSON-RPC Reference](https://github.com/conformal/btcd/wiki/Websocket-JSON-RPC-API)
  * [Websocket RPC Examples](https://github.com/conformal/btcd/wiki/Websocket-JSON-RPC-API#wiki-ExampleGoApplications)
* Conformal Bitcoin-related Go Packages:
  * [btcjson](https://github.com/conformal/btcjson) - Provides an extensive API for controlling and communicating with the client using JSON-RPC calls
  * [btcws](https://github.com/conformal/btcws) - Custom types for btcd websocket extension commands (registers the websocket extension commands with [btcjson](https://github.com/conformal/btcjson))
  * [btcwire](https://github.com/conformal/btcwire) - Implements the bitcoin wire protocol and is a core package from btcd
  * [btcchain](https://github.com/conformal/btcchain) - Implements Bitcoin block handling and chain selection rules
  * [btcscript](https://github.com/conformal/btcscript) - Implements the Bitcoin transaction scripting language
  * [btcec](https://github.com/conformal/btcec) - Implements support for the elliptic curve cryptographic functions needed for the Bitcoin scripts
  * [btcdb](https://github.com/conformal/btcdb) - Provides a database interface for the Bitcoin block chain
  * [btcutil](https://github.com/conformal/btcutil) - Provides Bitcoin-specific convenience functions and types