# Storage miner introduction

Storage miners provide continuous data storage services to the network, and the revenue of storage miners depends on various factors, including effective storage space, amount of stored data, traffic contribution, operational performance and other metrics. The contribution value R of storage miners can be expressed as:
``` shell
R=[\alpha f(PoSt)+\beta f(PoRep)+rf(PoF)+df(PoAs)]*x
```

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-44885ebc-7fff-7242-dd1f-38303337b6b8"><div dir="ltr" style="margin-left:0pt;" align="left">

Scale factor | Description | Default Value
-- | -- | --
\alpha | proof of space-time（PoSt） | 0.4
\beta | Proof-of-Replication (PoRep) | 0.2
r | Proof of Flow (PoF) | 0.3
d | Proof of Attack Signature (PoAS) | 0.1

</div><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">x indicates the collateral parameter, and miners with longer service time will be assigned a higher collateral parameter. In addition, the default value of the ratio will change accordingly as the network grows to different stages. The single-day revenue E1 of miner M1 depends on its contribution value R1 and the total amount of rewards released in a single day:

```shell
IE1 = R1/(R1+R2+R3+...+Rn)*I
```

</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->

</body>
</html>

# Storage miner operation manual

- Official operation guide on Github: https://github.com/CESSProject/cess-bucket

## 1. Mining equipment and its software preparation 

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8828d1ae-7fff-f42a-f0a0-8717760ba4d3"><h4 dir="ltr" style="line-height:1.200000104037198;margin-top:14pt;margin-bottom:4pt;"><span style="font-size:12pt;font-family:Arial;color:#666666;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mining equipment configuration&nbsp;</span></h4><p dir="ltr" style="line-height:1.200000104037198;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The OS requirement of the Storage server is as follows:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Item | Parameter
-- | --
Recommended OS and Version | Ubuntu_x64 18.04 or higher /CentOS 8.2 or higher

</div><br /><p dir="ltr" style="line-height:1.200000104037198;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Note: The machine must use a fixed public network IP. The traffic exit must be in the same network segment as the fixed public network IP. Execute the following command to confirm they are in the same network segment.&nbsp;&nbsp;</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

``` shell
curl ifconfig.co
```

Detailed instruction of operating system installation is not given here because different operating systems have different installation methods and some basic software packages may not be found. The formula to calculate the size of disk space: 1kb=1024byte

### 1) Firewall configuration

- Ubuntu system
Enter the command below, and open port range 15001~15010.

``` shell
sudo ufw allow 15001:15010/tcp
```

- CentOS system

  - Execute the command sudo firewall-cmd --state in the terminal to check the firewall status.

  - The firewall is closed if it shows “not running”, which means the soft firewall of the server itself will not block any ports. You can go directly to the next step.

  - The firewall is enabled If it shows “running”, enter the following command to open ports 15001-15010.

``` shell
sudo firewall-cmd --permanent --add-port=15001-15010/tcp
```
- Restart the firewall:

``` shell
sudo firewall-cmd --reload
```

- View the firewall rules:

``` shell
sudo firewall-cmd --list-all
```

- Note: 

Make sure ports are released in the range of 15001~15010 in the server provider's hardware firewall or security group policy: Since different server providers have different security group policy settings.<br>

Please consult the server provider and request to release ports in the range of 15001~15010.


### 2) Disk mounting 

Check the hard disk status using the df -h command:

``` shell
df -h
```

- The disk is not mounted If the hard drive for storage mining cannot be found. Use the fdisk -l command to view unmounted hard disks:

``` shell
fdisk -l
```

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1328.jpg)

The unmounted disk is /dev/vdb in the demonstration above. If the disk cannot be found, which means that the disk has not been installed successfully. Please restart the computer and install it. We will be using /dev/vdb to demonstrate the mounting operation. 

- Allocate the /dev/vdb disk

``` shell
fdisk /dev/vdb
```

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1329.jpg)

As shown in the picture above, enter n, p, 1, 2048, 1048575999, and w respectively. The number:1048575999 in the red box, indicates the size of the miner's own disk. Miners can see the size of their disk before entering it. 

- Format the newly divided disk into ext4 format

``` shell
mkfs.ext4 /dev/vdb
```
Enter y to continue If the system asks to proceed
Proceed anyway? (y,N) y

- Create /test directory to mount the disk. Using /test as an example

``` shell
mkdir /test
```
- Type it fstable

``` shell
echo "/dev/vdb /test ext4 defaults 0 0" >> /etc/fstab
```
Note: replace /dev/vdb with your own disk name. /test‟ has to be the same as created in the previous step.

- Reload fstable 

``` shell
mount -a
```
- Check the disk mounting status

``` shell
df -h
```

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1330.jpg)


As shown in the figure above, the disk is mounted successfully!

### 3) Install common libraries

``` shell
sudo apt upgrade

sudo apt install m4 g++ flex bison make gcc git curl wget lzip vim util-linux -y
```

### 4) Install Golang

- Use the following command to install Go 1.16.5 language. If the installation fails, go to the [Golang official website](https://go.dev/doc/install) to install Go 1.16.5 or higher.

- Download the Go1.16.5 tarball and extract it to the /use/local directory

``` shell
wget -c https://golang.org/dl/go1.16.5.linux-amd64.tar.gz -O - | sudo tar -xz -C
/usr/local
```

- Add the /usr/local/go/bin file to the path with the following command

``` shell
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc && source ~/.bashrc
```

- Check the Go version

``` shell
go version
```

Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1331.jpg)


### 5) Install pbc library

Follow the instructions below carefully line by line

``` shell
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

cd ..
```

### 6) Install the bucket

- Download cess-bucket from Github

``` shell
git clone https://github.com/CESSProject/cess-bucket.git
```

- Type cess-bucket

``` shell
cd cess-bucket

git checkout -b v0.4.2 v0.4.2
```

Note:

Since the storage miner program is constantly updated, the Storage miner needs to follow the latest version.


![](https://github.com/heyworld88/learngit/blob/master/8849EBA6-9F9D-4f2d-87FA-C047D21E08C5.png)

- Compile with go build command

``` shell
go build -o bucket cmd/main/main.go
```
Type ls command and the system shows the program bucket.

## 2. CESS Wallet Preparation 

- Please refer to the CESS Wallet section above for creating a CESS wallet. Please join [CESS Discord](http://discord.gg/cess) miner support sub-channel to receive TCESS tokens for staking.

- Miners need to create two wallet accounts.

  - Account 1: For staking, punishment, and identity verification. This wallet address must have TCESS tokens for staking, and the staking rule is 2000TCESS/T. (The raw seed or mnemonic seed will be used in modifying the configuration file). 

  - Account 2: For income (miners save their personal raw seed and mnemonic seed securely) 

## 3. Start mining

### 1）Use the bucket to generate the configuration file 

- conf. toml is generated in the current directory as a configuration file by default. The configuration file location can also be specified with -c or --config.

``` shell
chmod +x bucket 

sudo ./bucket default
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1331.jpg)

The word “ok” where the arrow is pointed means the miner configuration profile was installed successfully.

### 2）Fill in the configuration file information

``` shell
vim conf.toml
```

- Fill in personal configuration file information inside the quotation" " after typing “i”.

- The test chain RpcAddr is: wss://testnet-rpc.cess.cloud/ws/

- The content of the configuration file template is as follows:

``` shell
# The rpc address of the chain node
RpcAddr      = "wss://testnet-rpc.cess.cloud/ws/"


# Path to the mounted disk where the data is saved
MountedPath  = ""


# Total space used to store files, the unit is GB
StorageSpace = ""


# The IP address of the machine's public network used by the mining program
ServiceAddr  = ""


# Port number monitored by the mining program
ServicePort  = 15001

# The address of income account
IncomeAcc    = ""


# Phrase or seed of the signature account
SignaturePrk = ""


# The address of income account
IncomeAcc    = ""


# Phrase or seed of the signature account
SignaturePrk = ""
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1331.jpg)

Press the ESC key after filling in the information of the configuration file, and then type wq to return to the operation interface. 

 
### 3）On-Chain registration 


``` shell
sudo ./bucket register
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1334.jpg)


The word “ok” where the arrow is pointed means the registration is completed. All of the following bucket commands require this registration.
 

### 4）Run the bucket 

``` shell
sudo nohup ./bucket run > /dev/null 2>&1 &
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1335.jpg)

The returned number where the arrow is pointed is the process ID, which means that the mining program runs successfully. 

### 5）Miner information inquiry or query miner status

``` shell
sudo ./bucket state
```

- Operation demonstration:

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1336.jpg)

Detailed miner information is shown inside the red box. 

### 6）Increase the staking

``` shell
sudo ./bucket increase <deposit amount>
```

- <deposit amount> Fill in the amount to increase staking 

Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1337.jpg)

### 7）Exit the mining program

``` shell
sudo ./bucket exit
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1343.jpg)

### 8）Stake redemption

``` shell
sudo ./bucket withdraw <amount>
```

- Operation demonstration:

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1344.jpg)

Execute the exit mining instruction to exit mining before redeeming staking.

### 9）Bucket version information inquiry  

``` shell
sudo ./bucket version
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1345.jpg)






