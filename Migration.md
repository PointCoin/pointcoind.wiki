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
