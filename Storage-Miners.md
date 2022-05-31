# 1.Introduction

CESS-Bucket is the storage miner's client of the CESS ecosystem. You can easily implement a series of operations on a system with the simple command-line operation of CESS-Bucket. Github link: https://github.com/CESSProject/cess-bucket

The characteristics of CESS-Bucket are shown below:

●  Mature incentive mechanism for storage miners, with reasonable reward and punishment mechanism. 

●  Using the special mechanism of Proof of Data Reduplication and Recovery,  realize the low requirement of storage miner hardware. 

●  Perfect space-time proof mechanism, to archive storage miner's fairness and equity. 

# 2. Prerequisites

- public IP address

- Ubuntu_x64 ≥ 18.04

# 3. Storage miner operation process

## 3.1 Install Storage miners dependent-system

### Step1: Install Golang

<1>install golang environment: support Go1.16.5 or late

if you encounter issue of cannot download Golang by this comman, you can choose download Golang to your local path. And upload to your server path and unpack to the specified path: /usr/local. The Golang recommendation address is :https://go.dev/doc/install

```
wget -c https://golang.org/dl/go1.16.5.linux-amd64.tar.gz -O - | sudo tar -xz -C /usr/local
```


<2>You need to add /usr/local/go/bin to your specific path

```
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc && source ~/.bashrc
```

### Step2：  install Ubuntu system

In CESS-v0.4.0_alpha, storage miner can only be operated in Ubuntu. You need to execute this command to build the Ubuntu system.

Ubuntu：

- Ubuntu_x64 ≥ 18.04

```
sudo apt upgrade -y && sudo apt install m4 g++ flex bison make gcc git curl wget lzip util-linux -y
```

### Step3： Install pbc library

You need to install the pairing-based cryptography(pbc) library. You need to perform the following code line by line.After pbc installation, you need to connect the firewall to running the port.


```
sudo wget https://gmplib.org/download/gmp/gmp-6.2.1.tar.lz

sudo lzip -d gmp-6.2.1.tar.lz

sudo tar -xvf gmp-6.2.1.tar

cd gmp-6.2.1/

sudo chmod +x ./configure

sudo ./configure --enable-cxx

sudo make

sudo make check

sudo make install

cd ..

sudo wget https://crypto.stanford.edu/pbc/files/pbc-0.5.14.tar.gz

sudo tar -zxvf pbc-0.5.14.tar.gz

cd pbc-0.5.14/

sudo chmod +x ./configure

sudo ./configure

sudo make

sudo make install

sudo touch /etc/ld.so.conf.d/libpbc.conf

sudo test -s /etc/ld.so.conf.d/libpbc.conf

sudo sed -i "\$a /usr/local/lib" /etc/ld.so.conf.d/libpbc.conf || echo "/usr/local/lib" >> /etc/ld.so.conf.d/libpbc.conf

sudo ldconfig
```

### Step4：Souce code building

This step you need to building on the source code.

<1>clone code

```
git clone https://github.com/CESSProject/cess-bucket.git
```

<2>You need to access the Cess-bucket file

```
cd cess-bucket
```

<3>Complie with the Golang. After a successful compilation, you create an executable named "*bucket*"

```
go build -o bucket cmd/main/main.go
```

### Step5：Firewall

If your node firewall is enabled, you need to connect to the running port. Ensure that ports: 15001~15010 are released in the security group policy of the hardware firewall or the server provider.

Ubuntu：

please enter following command to connect to the running port.

```
sudo ufw allow 15001/tcp
```

### Step6：Polkadot Wallet

Enter the CESS blockchain explorer. The blockchain explorer link : 



# 4. Storage Miner Registration Operation


### Step1：Generate the configuration file format

Please perform following command to gernerate the configuration file format

```
chmod +x bucket

sudo ./bucket default
```

### Step2：Modify the configuration file

```
vim conf.toml
```

please complete the configuration information. There have configuration information explansion shown below.

```
# The rpc address of the chain node
RpcAddr      = ""

# Path to the mounted disk where the data is saved
MountedPath  = ""

# Total space used to store files, the unit is GB
StorageSpace = 1000

# The IP address of the machine's public network used by the mining program
ServiceAddr  = ""

# Port number monitored by the mining program
ServicePort  = 15001

# The address of income account
IncomeAcc    = ""

# phrase or seed of the signature account
SignaturePrk = ""
```

```
# The rpc address of the chain node
RpcAddr      = CESS blockchain network address. Our testnet rpc address is: wss://testnet-rpc.cess.cloud/ws/

# Path to the mounted disk where the data is saved
MountedPath  = The directory path you are going to store

# Total space used to store files, the unit is GB
StorageSpace = The storage capacity that you provide, unit is GB

# The IP address of the machine's public network used by the mining program
ServiceAddr  = Enter the IP address of your cloud server

# Port number monitored by the mining program
ServicePort  = 15001 （Port）

# The address of income account
IncomeAcc    = Account 1 public key address

# phrase or seed of the signature account
SignaturePrk = Account 2 Menemonic or Raw seed
```

### Step3:  Registered on the chain

In this step, you need to perform this command to register the generated information to the CESS chain.

```
sudo ./bucket register
```

**operation demonstrations**:

```
ubuntu@10-9-155-97:~/pbc-0.5.14/cess-bucket$ sudo ./bucket register
2022/05/24 15:30:58 Connecting to wss://testnet-rpc.cess.cloud/ws/...
[ok] Registration success
```

### Step4：Start mining！

Excute this command, you can start mining !

```
sudo nohup ./bucket run > /dev/null 2>&1 &
```

**operation demonstrations**:

The number returned represented your process ID.

```
ubuntu@10-9-155-97:~/pbc-0.5.14/cess-bucket$ sudo nohup ./bucket run > /dev/null 2>&1 &
[1] 22827
```

You can choose to view your logs in the blockchain explorer !

![image](https://user-images.githubusercontent.com/99243833/171187077-0771ee94-cdaf-417c-ab4b-d3a63b16b753.png)

# 5. Storage miner operation command

### 5.1 Global Command


| Flag        | Description                             |
| ----------- | --------------------------------------- |
| -c,--config | Custom profile                          |
| -h,--help   | Print help information                  |

<1>
Instruction:When you lost command operation, you can enter this command to get guide.

```
-h,--help
```

operation demonstration:

```
A mining program provided by cess platform for storage miners.

Usage:
  cess-bucket [command]

Available Commands:
  default     Generate configuration file template
  exit        Exit the mining platform
  help        Help about any command
  increase    Increase the deposit of mining miner
  register    Register mining miner information to the chain
  run         Start mining
  state       Query mining miner information
  version     Print version information
  withdraw    Redemption deposit

Flags:
  -c, --config string   Custom profile
  -h, --help            help for cess-bucket
```

<2>

Instruction: Enter this command when you need a customized profile.

operation demonstration:

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket default -config

[ok]  /home/ubuntu/pbc-0.5.14/cess-bucket/config_template.toml
```

### 5.2 bucket commands

**1. bucket version display**

- command

```
sudo ./bucket version
```

- operation demonstration

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket version

CESS-Bucket_V0.4.0
```

**2. Generate the configuration file template**

- command

```
sudo ./bucket default
```

- operation demonstration

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket default

[ok]  /home/ubuntu/pbc-0.5.14/cess-bucket/config_template.toml
```

**3. Register to chain**

- command: 

```
sudo ./bucket register
```

- operation demonstration

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket register

Connecting to wss://testnet-rpc.cess.cloud/ws/...

[ok] Registration success
```

**4. Quering miner information**

- command

```
sudo ./bucket state
```

- operation demonstration

```
2022/05/24 16:43:19 Connecting to wss://testnet-rpc.cess.cloud/ws/...
MinerId: C5
State: positive
StorageSpace: 88.00 MB
UsedSpace: 0.00 B
PledgeTokens: 2000 TCESS
ServiceAddr: 106.75.104.67:15001
```

**5. Exit the mining system**

- command

```
sudo ./bucket exit
```

- operation demonstration

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket exit

Connecting to wss://testnet-rpc.cess.cloud/ws/...

success
```

**6. Increase the deposite of miner's pledge**

- command

```
sudo ./bucket increase <deposite amount>
```

- operation demonstration

```
ubuntu@:~/pbc-0.5.14/cess-bucket$ sudo ./bucket increase 2000

Connecting to wss://testnet-rpc.cess.cloud/ws/...

success
```

7. Redemption of deposit miner pledge

- command

```
sudo ./bucket withdraw <amount>
```

- operation demonstration

```

```





