# Overview

For Project 2 you will need to use a free-tier micro instance on [Amazon's cloud](http://aws.amazon.com/). The goal is for everybody to have a server connected to our new cryptocurrency network. This way when you go to write your mining software, everyone will have the same computing power, and your mining success will depend on the performance of your implementation.

To do this, you'll need to register for an AWS account (unless you already have one), and set up an EC2 instance with the software you need to run pointcoin.  These instructions will take you through setting up an AWS account, launching  a virtual private server, installing the dependencies for PointCoin and getting your node connected to the PointCoin network.  Once you've done this, you'll be ready to start building your miner for Project 2, and you'll be on your way to becoming a pointilist maximus!

### Note

The goal of this guide is to get you set up with a virtual private server in Amazon's cloud
that runs all of the tools you need to interact with the PointCoin network. If you already have an AWS account and an EC2 instance, you can skip steps 0--3.

### Fair Warning
Be aware that this machine is going to be mining for the second part of project 2 and you will not be able to use a virtual machine on your laptop to mine on the PointCoin network. So make sure you have completed this guide before trying to write mining software. 

Also, these are instructions to configure a cloud server. There are quite a few variables here.
You may have problems, be patient and try to understand what is going on.

### Step 0/5 Verify that you can SSH

Make sure that you have access to a unix terminal or a terminal emulator. If you have
an ubuntu VM on a windows machine use the terminal there to run commands mentioned in this guide.  On Mac OS X, you can use the `terminal` application.

### Step 1/5 Register for an AWS account

Create an account on [aws.amazon.com](aws.amazon.com). If you already have one and your free tier hasn't expired use that. If it has expired or you do not have a credit card to use to set this up, let Dave know and we can provide an alternative.

Amazon will ask you to provide billing information during account setup. You will need a valid credit card for this, but if you abide by the free tier usage guidelines you should incur __no charges__ on this card. If you, mistakenly launch 20 machines instead of one or launch a Double XL instance Amazon will happily charge you for your mistake. So be wary!  (Don't be too scared though - Amazon charges for server usage by the hour, so even if you accidentally launch five instances, as long as you notice this and immediately turn them off, you will only incur a bill of a few cents. Just don't recklessly start many instances and leave them running.)

### Step 2/5 Configure and Launch an Instance

Once you've got your account, find the Management Console. Amazon's cloud offers quite a few different services, but we are only interested in using EC2 (Elastic Cloud Compute) to launch virtual private servers (Amazon calls them instances).

Once you are in EC2's web portal you should poke around for a bit. This is a service that lets
anybody (like you!) manage, create, and destroy entire web services. It is extremely powerful
and feature rich. You can learn a lot more about this and other cloud services by taking the Cloud Computing course, but you won't need to use any of the complex features for this class. 

Find the `Launch Instance` button and click it. The images below will guide you through the launching process.  Make sure you read what the launch wizard is saying. All of it is important.

Select the official ubuntu AMI.

![](http://imgur.com/bI0mKk6.png)

Verify that micro-instance is selected. Click Next.

![](http://imgur.com/nTcwMLr.png)

Name your machine after your favorite pet or cookie. Click Next.

![](http://imgur.com/nluvXZm.png)

If you want your machine to reachable by your classmates add a custom TCP Rule. Otherwise click Review and Launch.

![](http://imgur.com/OOyRNIt.png)

Check your settings, then hit launch!

![](http://imgur.com/ejgM0ZV.png)

Download the key pair. This is the key you will use to ssh into the machine.

Note that Amazon generated your private key, and you are now storing it on your machine.  You'll use this key to connect to the server (which validates it using the corresponding public key). Unlike when you generate key pairs for bitcoin addresses, here it makes sense to trust Amazon to generate your private key.  After all, you are using it to authenticate yourself to a machine owned by Amazon, and trusting them with everything you do on this machine.  It would not be wise, though, to use your EC2 instance to generate a bitcoin key pair that you plan to send a lot of money to!


Finally, launch the instance


![](http://imgur.com/2DCjsbK.png =400px)

If everything went smoothly a confirmation dialogue will appear. You should be able to find your way back to the console and see a machine starting up.


![](http://imgur.com/laY7Bch.png)

Now that you your own private server its time to connect to it via ssh for the first time!

### Step 3/5 Connect to Your Instance

SSH is a protocol for authenticating to a server using asymmetric cryptography.

Using your ssh client, use a command like this one to connect to your machine:

```
> ssh -i ~/path/to/your/key.pem ubuntu@aws.ip.addr
```

Verify that your server is an ubuntu machine by running `uname -a` It should return something like this:

```bash
ubuntu@ip-172-31-58-110:~$ uname -a
Linux ip-172-31-58-110 3.13.0-44-generic #73-Ubuntu SMP Tue Dec 16 00:22:43 UTC 2014 x86_64 x86_64 x86_64 GNU/Linux
```

### Step 4/5 Install and Configure the System

##### Install Go

Install go on your server, following the [Go installation directions](https://golang.org/doc/install).  

**Note:** Don't use `apt-get` to install go.  It installs an old version which is incompatible with the libraries we are using.

##### Set the Go Environment Variables
Make sure you add the line `export GOPATH=/path/to/empty/dir` (e.g., `export GOPATH=/home/ubuntu/mygo`, and create the directory, `mkdir ~/mygo`) to your `~/.bashrc` file. This configures the GOPATH env var.

Additionally add `export PATH=$PATH:$GOPATH/bin:/usr/local/go/bin` to your `~/.bashrc` file. This lets you use the binaries built by go get like you use any other system tool.

Load these new environment variables into your shell with this command.

```
> source ~/.bashrc
```

Finally, check that the variables are set in your shell.

```
> echo $GOPATH
/home/ubuntu/mygo
> which go
/usr/local/go/bin/go
```

##### Checking Yourself

If you did everything right the output of the command `go version` should look like this. Notice the version number, it should be equal to or greater than 1.4.
```bash
ubuntu@ip-172-30-0-201:~$ go version
go version go1.4.1 linux/amd64
```

#### Install Mercurial and Git

To install PointCoin, you need to first install Mercurial (a version control system):

```bash
sudo apt-get install mercurial
```

And on some systems, git as well:

```bash
sudo apt-get install git
```

##### Open port 22228 to the World

In order to join the peer-to-peer network, you need to open a port on your EC2 node and turn off the ubuntu firewall.

To turn off the firewall,
```bash
> sudo ufw disable
```

To open the network port on your EC2 node, select the Security Group for your node in the AWS web console and add a Custom TCP rule. It should allow TCP traffic from any IP address on port `22228`.

![](http://i.imgur.com/ST2rryi.png?1)


##### Checking yourself

Once you get pointcoind running you can check if you properly opened the port if you are running into trouble with peers connecting to you. A quick command to see if something is reachable and listening at a port is the following command. It tries to establish a TCP connection to the specified IP and port and then immediately closes it.

Try running it on your local machine (or a friends unix machine) and direct `nc` to connect to your pointcoin node. It will echo 0 on success and 1 or something else on failure.

```
nc -z <your-node-ip> 22228; echo $?
```



### Step 5/5 Download, Build and Run PointCoin Binaries

The final step is to get all of the command line tools that let you interact with PointCoin
We have written up an overview of what the three binaries do [here](https://github.com/PointCoin/pointcoind/wiki/Using-PointCoin-Binaries). Just read the overview for now.

Once you understand what you are installing, use the `go get` subcommand to install the tools. 
Do it in two commands. The first one downloads `pointctl` and `pointcoind`.
The second downloads a pointcoin wallet named `wallet`.

```
> go get -v github.com/PointCoin/pointcoind
> go get -v github.com/PointCoin/wallet
```

Now try to build pointcoind, pointctl and wallet. Note that some people have had trouble with this (it seems to depend on things that vary across EC2 micro instances). If you run into errors building btcec, see [this discussion](http://bitcoin-class.org/starting-project-2.html).

```
> go build -v github.com/PointCoin/pointcoind
> go build -v github.com/PointCoin/pointcoind/cmd/pointctl
> go build -v github.com/PointCoin/wallet
```

Verify that the build worked by trying to run pointcoind!

```
> ./pointcoind --version
pointcoind version 0.2.5-student-edition
```

Note: You should also put these tools on your local machine if you are more comfortable
writing code locally for part 2.


### Interact with PointCoin

We have written an overview of what the binaries do here: [Using PointCoin](https://github.com/PointCoin/pointcoind/wiki/Using-PointCoin-Binaries).  Read the descriptions there, and set up your pointcointd node and wallet.