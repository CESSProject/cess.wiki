
# Storage miner operation manual

## 1. Mining equipment and its software preparation 

 
Mining equipment configuration&nbsp;
The OS requirement of the Storage server is as follows:

| Item                       | Parameter                                        |
| -------------------------- | ------------------------------------------------ |
| `Recommended OS and Version` | `Ubuntu_x64 18.04 or higher /CentOS 8.2 or higher `|


Note: The machine must use a fixed public network IP. The traffic exit must be in the same network segment as the fixed public network IP. Execute the following command to confirm they are in the same network segment.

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
Disk /dev/vdb: 30 GiB, 32212254720 bytes, 62914560 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

The unmounted disk is /dev/vdb in the demonstration above. If the disk cannot be found, which means that the disk has not been installed successfully. Please restart the computer and install it. We will be using /dev/vdb to demonstrate the mounting operation. 

- Allocate the /dev/vdb disk

``` shell
fdisk /dev/vdb
Enter and press Enter:
n
p
1
2048
the value after default
w
```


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

![](https://raw.githubusercontent.com/heyworld88/learngit/master/Screenshot_51.png)


As shown in the figure above, the disk is mounted successfully!

## 2. Download the cess-nodeadm and install
``` shell
wget https://github.com/CESSProject/cess-nodeadm/archive/v0.1.0.tar.gz
tar -xvf v0.1.0.tar.gz
cd cess-nodeadm-0.1.0
sudo ./install.sh
```

If the following exception occurs,please execute the 'sudo ./install.sh' command several times
'[ERROR] download image cesslab/cess-bucket:latest failed, try again later'

if execute the 'sudo ./install.sh' command and 'Install success' appears,the installation is successful

## 3. CESS Wallet Preparation

- Please refer to the CESS Wallet section above for creating a CESS wallet. Please join [CESS Discord](http://discord.gg/cess) miner support sub-channel to receive TCESS tokens for staking.

- Miners need to create two wallet accounts.

  - Account 1: For staking, punishment, and identity verification. This wallet address must have TCESS tokens for staking, and the staking rule is 2000TCESS/T. (The raw seed or mnemonic seed will be used in modifying the configuration file). 

  - Account 2: For income (miners save their personal raw seed and mnemonic seed securely) 

## 4. Install bucket
### 1) add the bucket configuration
``` shell
cess config set +Enter
```
![](https://raw.githubusercontent.com/CESSProject/W3F-illustration/main/gitbook-build/image7.png)

If the following exception occurs,please execute the 'cess config set +Enter' command several times

'[ERROR] download image cesslab/cess-bucket:latest failed, try again later'

### 2) start bucket
``` shell
cess start bucket
```
### 3) bucket status
success:
``` shell
cess  status bucket
```

![](https://raw.githubusercontent.com/CESSProject/W3F-illustration/main/gitbook-build/image4.png)

fail:
``` shell
docker logs bucket
```

if the following exception log appears,please clean up the mount directory

![](https://raw.githubusercontent.com/CESSProject/W3F-illustration/main/gitbook-build/err3.png)

for example : 
``` shell
rm -rf /cess (/cess is the mount path)
cess stop bucket
cess start bucket
```

## 5. Update config

### 1)  update IncomeAcc
``` shell
cess bucket update_income [account]
```
### 2)  update Address
``` shell
cess bucket update_address [ip:port]
```
## 6. Query miner information
``` shell
cess bucket state
```