This guide will help you migrate from a pointcoin version 0.1.0 to pointcoin version 0.2.4.

Quick overview: turn off old code, remove old data, get new code, configure, run new code.

If you have any problems comment on the [announcement](http://bitcoin-class.org/project-2-new-network-up.html)! That way we can all track them better!

###Turn off your node

Shut down previous pointcoind/wallet with:

```bash
> pgrep pointcoind # check to see if it's running
5161
> pkill pointcoind
> pkill wallet
> pgrep pointcoind # Should return nothing
```
###Remove the old data
Remove the old block chain and the old wallet information:
```
rm -rf ~/.pointcoind/data 
rm -rf ~/.wallet/mainnet
```

###Get the new code
Download and build the updated code:
```bash
> go get -u -v github.com/PointCoin/pointcoind/...
> go get -u -v github.com/PointCoin/wallet/...
```
To build:
```bash
> go build -v github.com/PointCoin/pointcoind ...
> go build -v github.com/PointCoin/pointcoind/cmd/pointctl ...
> go build -v github.com/PointCoin/wallet ...
```
###Verify

Verify that the update worked:
```bash
> ./pointcoind --version
pointcoind version 0.2.4-student-fork-edition
```

###Config file
Managing peers: Bitcoin full nodes are designed to not trust any single peer.  If a peer were trusted, and relied on that peer for all network information (namely peers to connect to), a [sybil attack](http://en.wikipedia.org/wiki/Sybil_attack) could be executed.  As there are such few nodes on PointCoin, and your PointCoin node initially connects to only a peer or two (as specified in the pointcoind.conf file), the measures built in to prevent a sybil attack are preventing our nodes from connecting to each other!  Our hack to circumvent this limitation will be to explicitly specify all nodes we want our node to attempt a connection with.  Thus, all of our possible peers will be listed in our `pointcoind.conf` file.

Refer to this wiki page for all publicly listed peers:
https://github.com/PointCoin/pointcoind/wiki/Publicly-Listed-IP-Address

####Update
Update `pointcoind.conf`. Make sure you have the externalip flag set and you add the list of peers to your file from [here](https://github.com/PointCoin/pointcoind/wiki/Publicly-Listed-IP-Address).


```
rpcuser=*username*
rpcpass=*password*
externalip=*ipaddress*

# include all peers from the publicly listed ip wiki page (delete this line after you do that!)

```

####Add your IP to the wiki
Add your nodes IP address to the list of publicly listed IPs [here](https://github.com/PointCoin/pointcoind/wiki/Publicly-Listed-IP-Address).

###Verify the port is open
Ensure port 22228 is open on EC2.  Refer to instruction in step two of [Installing PointCoin on AWS](https://github.com/PointCoin/pointcoind/wiki/Installing-PointCoin-on-AWS) to open the port up if you haven't already.

###Start up the new version
Start up the new pointcoind:
```bash
> pointcoind -d debug -C ~/.pointcoind/pointcoind.conf
```

Start up a wallet:
```bash
> wallet -C path/to/wallet.conf
```

Wait 5 minutes and see if `pointctl getpeerinfo` reports more than two peer and getinfo is reporting a much smaller blockchain. If this is the case then you are successfully connected to the new network and peers can find you. For all of our sake leave your node on (using nohup) and if you start mining leave your miner on for a few hours/over night.

Check out the blockexplorer [here](http://safari.bitcoin-class.org) to verify that your node has the same blockchain that ours do.

The very last thing you are going to have to do is setup a new encrypted wallet. So:

```bash
> pointctl --wallet createencryptedwallet [passphrase]
> pointctl --wallet getnewaddress
```