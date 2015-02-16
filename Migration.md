We are resetting pointcoind due to unresolved forks and out of memory issues

Delete your blockchain.
```bash
rm -rf $HOME/.pointcoind/data
```

Update you binary
```bash
go get -u -v github.com/PointCoin/pointcoind
```

Run it

TODO
CODE Changes:
======
Change min difficulty: between mainnet and simnet

10 minutes block time

1:30 difficulty time

change wire header bits

OTHER
======
Stage commits

write announcement

get nodes mining on da new network.