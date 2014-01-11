### Table of Contents
1. [Overview](#Overview)<br />
2. [Client-Only](#Client)<br />
2.1 [Description](#ClientDescription)<br />
2.2 [Command Line Example](#ClientCLIExample)<br />
2.3 [Config File Example](#ClientConfigFileExample)<br />
3. [Client-Server via Tor Hidden Service](#HiddenService)<br />

<a name="Overview" />
### 1. Overview

btcd provides full support for anonymous networking via the [Tor Project](https://www.torproject.org/), including [client-only](#Client) and [hidden service](#HiddenService) configurations.

While it is easier to only run as a client, it is more beneficial to the Bitcoin network to run as both a client and a server so others may connect to you to as you are connecting to them.  We recommend you take the time to setup a Tor hidden service for this reason.

<a name="Client" />
### 2. Client-Only

<a name="ClientDescription" />
**2.1 Description**<br />

Configuring btcd as a Tor client is straightforward.  Assuming you already have Tor installed and working properly, all that typically needs to be done is specify the `--proxy` flag via the btcd command line or specify it in the btcd configuration file.  Typically the Tor proxy address will be 127.0.0.1:9050 (if using standalone Tor) or 127.0.0.1:9150 (if using the Tor Browser Bundle).  If you have Tor configured to require a username and password, you may specify them with the `--proxyuser` and `--proxypass` flags.

By default, btcd assumes the proxy specified with `--proxy` is a Tor proxy and hence will send all traffic, including DNS resolution requests, via the specified proxy.

NOTE: Specifying the `--proxy` flag disables listening by default since you will not be reachable for inbound connections unless you also configure a Tor [hidden service](#HiddenService).

<a name="ClientCLIExample" />
**2.2 Command Line Example**<br />

```bash
$ ./btcd --proxy=127.0.0.1:9050
```

<a name="ClientConfigFileExample" />
**2.3 Config File Example**<br />

```text
[Application Options]

proxy=127.0.0.1:9050
```

<a name="HiddenService" />
### 3. Client-Server via Tor Hidden Service

Under construction