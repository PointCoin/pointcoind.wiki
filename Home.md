### About
btcd is a full node bitcoin implementation written in [Go](http://golang.org).

### Getting Started
* Under construction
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