Shut down previous pointcoind/wallet.



Download and build the updated code:
```bash
> go get -u -v github.com/PointCoin/pointcoind/...
> go get -u -v github.com/PointCoin/wallet/...
```

**NOTE** We are not cleaning anything here.


Update pointcoind.conf (added external IP flag, new IP addresses):
rpcuser=*username*
rpcpass=*password*
externalip=*ipaddress*
addpeer=75.75.4.23
addpeer=54.86.124.18


Remove the old block chain and the old wallet information:
rm -rf ~/.pointcoind/data 
rm -rf ~/.wallet/mainnet

Ensure port 22228 is open on ec2

Start up new pointcoind:
pointcoind -d debug -C ~/.pointcoind/pointcoind.conf

