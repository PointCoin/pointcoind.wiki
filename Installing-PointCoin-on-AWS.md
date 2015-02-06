# Overview
For project 2 you are going to need to set up a free-tier micro instance using Amazon's 
[cloud](http://aws.amazon.com/). The goal is for everybody to have a server connected 
to the classes own network. This way when you go to write your mining software in part 2
nobody has a computing speed advantage over anybody else. This gives everybody a fair
shot at mining blocks using software that they have written. 

To do this, we have to go through some more setup. Some of it you have done before,
but it may be different the second time if you are using a different operating system
on your local machine.

In summary, these instructions will take you through setting up an AWS account, launching 
a virtual private server, installing the dependencies for PointCoin and getting 
you connected to the PointCoin network. Part 2 of the homework assumes that you have 
done this setup and you will depend on this setup while mining PointCoins. 

### Note

The goal of this guide is to get you set up with a virtual private server in Amazon's cloud
that runs all of the tools you need to interact with the PointCoin network. For someone who
has set up an EC2 instance on Amazon, steps 0 through 3 will be redundant.


### Fair Warning
Be aware that this machine is going to 
be mining for the second part of project 2 and you will not be able to use a virtual
machine on your laptop to mine. 
So make sure you have completed this guide before trying to write mining software. 

Also, these are instructions to configure a cloud server. There are quite a few variables here.
You may have problems, be patient and try to understand what is going on.

### Step 0/5 Verify that you can SSH

Make sure that you have access to a unix terminal or a terminal emulator. If you have
an ubuntu VM on a windows machine use the terminal there to run commands mentioned in this guide.

### Step 1/5 Register an AWS account

Create an account on aws.amazon.com using your school email. If you already have one and 
your free tier hasn't expired use that. If it has expired, come talk to us.

Amazon will ask you to provide billing information during account setup. 
If you abide by the free tier usage guidelines
you should incur __no charges__ on this card. If you, mistakenly launch 20 machines instead of one or 
launch a Double XL instance Amazon will happily charge you for your mistake. So be wary!

However, Amazon charges for server usage by the hour, so if you accidentally launch five instances, 
and immediately turn them off, you will only incur a bill of a few cents. Just don't leave anything on and forget about it!


### Step 2/5 Configure and Launch an Instance

Once you've got your account, make your way to the Management Console. Amazon's cloud offers
quite a few different services, but we are only interested in using EC2 (Elastic Cloud Compute)
to launch virtual private servers (Amazon calls them instances).

Once you are in EC2's web portal you should poke around for a bit. This is a service that lets
anybody (like you!) manage, create, and destroy entire web services. It is extremely powerful
and feature rich. UVA even has a class devoted to teaching you what all the buttons do! 

Fortunately we are interested in only one button, the Launch Instance button. 
Find that button and click it. These images below are just to prompt you down the right path.
Make sure you read what the launch wizard is saying. All of it is important.

Select the official ubuntu AMI.

![](http://imgur.com/bI0mKk6.png)

Verify that micro-instance is selected. Click Next.


![](http://imgur.com/nTcwMLr.png)

Name your machine after your favorite pet. Click Next.


![](http://imgur.com/nluvXZm.png)

If you want your machine to reachable by your classmates add a custom TCP Rule. Otherwise click Review and Launch.


![](http://imgur.com/OOyRNIt.png)

Check your settings, then hit launch!


![](http://imgur.com/ejgM0ZV.png)

Download the keypair. This is the key you will use to ssh into the machine.


![](http://imgur.com/2DCjsbK.png =400px)

If everything went smoothly you should end up back in the console, with a machine starting up.


![](http://imgur.com/laY7Bch.png)


Now that you your own private server its time to connect to it via ssh for the first time!

### Step 3/5 Connect to Your Instance

If you have never used SSH before come to office hours!
Using your ssh client, use a command like this one to connect to your machine:

```
> ssh -i ~/path/to/your/key.pem ubuntu@aws.ip.addr
```

Verify that your server is what you think it is, by running `uname -a`


### Step 4/5 Install Go

Just like last time, but on a cloud machine! Here are some gotchas people came to us last time we did this:

##### Don't use apt-get to install go
It installs an old version which is incompatible with the libraries we are using.

##### Set the Go Environment Variables
Make sure you add the line `export GOPATH=/path/to/empty/dir` to your `~/.bashrc` file.
This configures the GOPATH env var.

Additionally add `export PATH=$PATH:$GOPATH/bin` to your `~/.bashrc` file. This lets you use the binaries built by go get like you use any other system tool.

##### Checking Yourself

If you did everything right the output of the command `go version` should look like this. Notice the version number (1.4).
```bash
ubuntu@ip-172-30-0-201:~$ go version
go version go1.4.1 linux/amd64
```

### Step 5/5 Download, Build and Run PointCoin Binaries

The final step is to get all of the command line tools that let you interact with PointCoin
We have written up an overview of what the three binaries do [here](https://github.com/PointCoin/pointcoind/wiki/Using-PointCoin-Binaries). Just read the overview for now.

Once you understand what you are installing, use the go get subcommand to install the tools. 
Do it in two commands. The first one installs and builds `pointctl` and `pointcoind`.
The second installs the `wallet`

```
> go get -u github.com/PointCoin/pointcoind/...
> go get -u github.com/PointCoin/wallet/...
```

Then verify that the install worked by trying to run pointcoind!

```
ubuntu@ip-172-30-0-201:~$ pointcoind --version
pointcoind version 0.1.0-student-edition!
```

Note: You should also put these tools on your local machine if you are more comfortable
writing code locally for part 2.

### Step 6/5 Interact with pointcoin
We have written an overview of what the binaries do [here](https://github.com/PointCoin/pointcoind/wiki/Using-PointCoin-Binaries).