It is actually very straight forward to launch a new block chain with PointCoin. What follows are the steps to create a two node network with a single miner and a node serving a block explorer. Additionally, an AMI of a functioning block explorer is available under with the id [ami-18495970].

# Prerequisites

- Two nodes that can have an up to date version of pointcoind (v0.2.5 at time of writing) running that are reachable from the internet.
- Empty `~/.pointcoin/data` directories. (Just delete it with `rm -rf ~/.pointcoin/data`)
- Port 22228 must be open on both machines.
- Port 80 on the block explorer
- Two DNS A records for `one.seed.bitcoin-class.org` and `two.seed.bitcoin-class.org` that point at the nodes. (Order doesn't matter)
- An RPC block miner.


# Step 1: Connect the nodes

Launch both pointcoind nodes. Use the `add` RPC command from node to connect the two pointcoind nodes. 

# Step 2: Turn on the miner

Be sure to set your Coinbase message to something clever, this will surely be the most common miner initially.
Once connected, turn on the miner. It should start immediately finding blocks and broadcasting them.

# Step 3: Setup the block explorer

Use a forward proxy like [nginx](http://nginx.org/en/) to proxy traffic to the block safari. Turn on the block explorer once the miner has increased the difficulty to a reasonable level (this shouldn't take long).

# Step 4: Watch

Both nodes should happily communicate and serve as the backbone of the network. In the past we have seen out of memory issues with these machines, so using something like [supervisor](http://supervisord.org/) to automatically restart the processes on these machines is advised.

