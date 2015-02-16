Shut down previous pointcoind/wallet.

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
pointcoind version 0.2.1-student-fork-edition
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

Get back to mining.