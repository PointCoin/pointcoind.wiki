Shut down previous pointcoind/wallet with:

```bash
> pgrep pointcoind # check to see if it's running
5161
> pkill pointcoind
> pkill wallet
> pgrep pointcoind # Should return nothing
```

Remove the old block chain and the old wallet information:
```
rm -rf ~/.pointcoind/data 
rm -rf ~/.wallet/mainnet
```


Download and build the updated code:
```bash
> go get -u -v github.com/PointCoin/pointcoind/...
> go get -u -v github.com/PointCoin/wallet/...
```

**NOTE** We are not cleaning anything here.

Verify that the update worked:
```bash
> pointcoind --version
pointcoind version 0.2.2-student-fork-edition
```
---
Managing peers: Bitcoin full nodes are designed to not trust any single peer.  If a peer were trusted, and relied on that peer for all network information (namely peers to connect to), a [sybil attack](http://en.wikipedia.org/wiki/Sybil_attack) could be executed.  As there are such few nodes on pointcoin, and your pointcoin node initially connects to only a peer or two (as specified in the pointocind.conf file), the measures built in to prevent a sybil attack are preventing our nodes from connecting to each other!  Our hack to circumvent this limitation will be to explicitly specify all nodes we want our node to attempt a connnection with.  Thus, all of our possible peers will be listed in our `pointcoind.conf` file.

Refer to this wiki page for all publically listed peers:
---

Update pointcoind.conf (added external IP flag, new IP addresses):
```
rpcuser=*username*
rpcpass=*password*
externalip=*ipaddress*
addpeer=54.86.124.18
```

Ensure port 22228 is open on ec2

Start up the new pointcoind:
```
pointcoind -d debug -C ~/.pointcoind/pointcoind.conf
```

Wait 10 minutes and see if `pointctl getpeerinfo` reports more than one peer. If this is the case then you are successfully connected to the new network and peers can find you. For all of our sake leave your node on and if you start mining leave your miner on for a few hours/over night.
