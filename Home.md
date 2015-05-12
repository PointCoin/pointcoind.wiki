```
    ____        _       __  ______      _     
   / __ \____  (_)___  / /_/ ____/___  (_)___ 
  / /_/ / __ \/ / __ \/ __/ /   / __ \/ / __ \
 / ____/ /_/ / / / / / /_/ /___/ /_/ / / / / /
/_/    \____/_/_/ /_/\__/\____/\____/_/_/ /_/ 
```
PointCoin is a tool to get university level students interacting and mining with a block chain based digital currency.

We currently have two guides written to get students up to speed:  
+ [Installing PointCoin on AWS](Installing-PointCoin-on-AWS)
+ [Using PointCoin binaries](Using-PointCoin-Binaries)
+ [Launching a New Chain](Launching-a-New-Chain)

Classes using PointCoin:  
+ [cs4501:CryptocurrencyCafe](http://bitcoin-class.org/), by [Dave Evans](http://www.cs.virginia.edu/~evans/), at the University of Virginia.

Package Documentation:
+ Each package has a link to its documentation in its readme. [Here](http://godoc.org/github.com/PointCoin/pointcoind) is pointcoind's.

---
#### FAQ:
**Why did you name it PointCoin?**  
For every block the student mines they earn a single point on their assignment.  
100 blocks = 100 percent!

**What are the differences between Bitcoin and PointCoin?**

PointCoin's block reward is a constant 10 points per block. A block difficulty retarget is every 24 blocks, which is every four hours. PointCoin addresses start with a P. Finally PointCoin's default port is 22228 and every PointCoin wire message starts with `0xbaceface` instead of Bitcoin's `0xd9b4bef9`.

Bitcoin's simnet genesis block is used along with the simnet proof of work limit, and the simnet genesis hash.

PointCoin has four DNS seeds:

```
one.seed.nskelsey.com
two.seed.kuck.io
red.seed.bitcoin-class.org
blue.seed.bitcoin-class.org
```