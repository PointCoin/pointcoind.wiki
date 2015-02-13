This overview assumes `PointCoin/pointcoind/` and `PointCoin/wallet` have been installed.
Refer to [this](Installing-PointCoin-on-AWS) wiki page for installation guidance.

##Introduction

The [developers](https://conformal.com/) of btcsuite separated their full node implemenation into 
function independent packages for efficiency, safety, and intuitive development.  You 
can read more about that decision [here](https://blog.conformal.com/btcd-not-your-moms-bitcoin-daemon/).
For now there are three binaries you need to be familiar with:

+ `pointcoind`
+ `wallet`
+ `pointctl`

`pointcoind` contains the fundamental functions of a pointcoin [full node](https://en.bitcoin.it/wiki/Full_node).  
`wallet` contains the functions to interface with your pointcoin private keys.  
`pointctl` is the command line interface to interact with the RPC functions within pointcoind and wallet.

###Quick Overview
1. We will configure `pointcoind`
2. We will download the pointcoin block chain
3. We will daemonize `pointcoind`
4. We will configure `wallet`
5. We will daemonize `wallet`
6. We will configure `pointctl`
7. We will interact around the `pointctl` functions

## pointcoind
### Step 1: Create a pointcoin configuration file
Create a file in your home directory titled `pointcoind.conf`.  Within we will define the RPC username, the RPC 
password, and some initial peers for pointcoind to connect to.  To see more configuration parameters, view the 
this [sample](https://github.com/PointCoin/pointcoind/blob/master/sample-btcd.conf) .conf.

Add these four lines to the pointcoind.conf file:
```
rpcuser=*add_your_username_here*
rpcpass=*add_your_password_here*
externalip=*the_external_ip_of_your_server*
addpeer=54.84.178.186
addpeer=54.152.35.87
```

Note that external ip of your server is the same ip you used to ssh into the machine.

### Step 2: Start up pointcoind for the first time
Run this command anywhere to start pointcoind:
```
pointcoind -d debug -C /path/to/pointcoind.conf
```

pointcoind will now sync the local chain with the network chain.  The initial download takes a few minutes, 
so kick back and listen to a few tunes.  Stdout will calm down after all blocks have been downloaded 
(you can look at the block timestamp to see where in the process download is).

### Step 3: Daemonize pointcoind
Pointcoind does not daemonize, thus when you exit your server's shell the pointcoind process will 
cease.  To keep pointcoind running we will use [nohup](http://linux.die.net/man/1/nohup).

Shutdown pointcoind by pressing `control` + `c` (often abbreciated as: `C^c`).  Relaunch pointcoind using the command:
```
nohup pointcoind -d debug -C /path/to/pointcoind.conf > pointcoin.log &
```
Now, all outputs of pointcoind are logged to the `pointcoin.log` file.  You can monitor that file in a terminal by doing,
```
tail -f pointcoin.log
```

### Joining the Network

In order to join the peer-to-peer network, you need to open a port on your EC2 node and turn off the ubuntu firewall.

To turn off the firewall,
```bash
sudo ufw disable
```
 
To open the network port on your EC2 node, select the Security Group for your node and add a Custom TCP rule.  It should allow TCP traffic from any IP address on port `22228`.


## wallet
The wallet of pointcoin is contained within a seperate process.  We will create a config file then daemonize this 
wallet process. To interact with the wallet, `pointctl` will be utilized (more on that in a bit).


### Step 4: Create a wallet configuration file
Create a file in your home directory titled `wallet.conf`.  Within define the RPC username 
and RPC wallet you used to configure pointcoind.  The contents of `wallet.conf` should contain:

```
username=your_username_here
password=your_password_here
```

### Step 5: Daemonize wallet
Same idea as daemonizing `pointcoind`; we will utilize nohup again.  Execute:
```
nohup wallet -C /path/to/wallet.conf > wallet.log &
```
All outputs of wallet are logged to the `wallet.log` file.  You can monitor that file in a terminal by executing,
```
tail -f wallet.log
```



## pointctl
### Step 6: Configure pointctl

To use `pointctl`, you need to set up a configuration file.  The default location is `/home/ubuntu/.pointctl/pointctl.conf` (you'll need to `mkdir ~/.pointctl` and then create this file).  It should contain the first two lines from your `pointcoind.conf` file (with the same username and password):

````
rpcuser=your_username_here
rpcpass=your_password_here
````

### Step 7: Interact with pointctl

Try running `pointctl` with different parameters to observe the pointcoin blockchain:

|command                                      |description
|:--------------------------------------------|:----------
|`pointctl getblockhash 0`                    |Hash of the pointcoin genesis block
|`pointctl getblock [block 0 hash]`           |Contents of the genesis block
|`pointctl getrawtransaction [tx hash]`       |Dump raw hex of some transaction
|`pointctl decoderawtransaction [tx raw hex]` |Decodes raw hex of tx into readable format
|`pointctl getblockcount`                     |Height of the pointcoin block chain
|`pointctl getbestblockhash`                  |Hash of the highest block in chain
|`pointctl getrawmempool`                     |All unconfirmed transactions
|`pointctl getconnectioncount`                |Number of peers local node is connected to
|`pointctl getpeerinfo`                       |Information about fellow peers
|`pointctl getnetworkhashps`                  |The network hash rate (sha256 hashes / second)
|`pointctl getinfo`                           |Information about the local node


To generate a pointcoin address, execute the following two commands:
```bash
> pointctl --wallet createencryptedwallet <passphrase>
> pointctl --wallet getnewaddress
```

To see the balance within your wallet, reenter your wallet passphrase (required once per session) then use `listreceived by address`:
```bash
> pointctl --wallet walletpassphrase <password>
> pointctl --wallet listreceivedbyaddress
```