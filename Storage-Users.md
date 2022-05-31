# overview

1. [Introduction](https://github.com/CESSProject/cess/wiki/Storage-Users#1introduction)

2. [Prerequisites](https://github.com/CESSProject/cess/wiki/Storage-Users#2prerequisites)

   2.1 [Software Requirements](https://github.com/CESSProject/cess/wiki/Storage-Users#software-requirements)

   2.2 [Hardware Requirements](https://github.com/CESSProject/cess/wiki/Storage-Users#hardware-requirements)

3. [Install Storage user dependence system](https://github.com/CESSProject/cess/wiki/Storage-Users#3-store-user-operation-process)

4. [Storage User operation commands](https://github.com/CESSProject/cess/wiki/Storage-Users#4-storage-user-function-operation-guide)

   4.1 [Global Configuration Commands](https://github.com/CESSProject/cess/wiki/Storage-Users#global-configuration-commands)

   4.2 [Get TCESS](https://github.com/CESSProject/cess/wiki/Storage-Users#42-get-tcess)

5. [Functionalities](https://github.com/CESSProject/cess/wiki/Storage-Users#5-functionalities)



# 1.Introduction
CESS-Portal is the client of the CESS storage ecosystem. Through the simple command-line operation of CESS-Portal, you can easily implement a series of operations such as purchasing space, querying space, uploading & downloading files, and querying file information on the Linux system. Github link: https://github.com/CESSProject/cess-portal

CESS-Portal has the following characteristics:

● Providing space storage services instead of single file storage

● High data security, Proxy Re-Encryption Mechanism achieves data encryption

● With efficient data retrieval and return, PoDR2 provides high-frequency data operations

● Supporting enterprise-level commercial storage, smart space management to allow ultra-large-capacity storage services


# 2.Prerequisites

### 2.1 Software Requirements

●  Centos system 

●  Go1.17 version or above


●  Git language 

### 2.2 Hardware Requirements
● Video memory 8GB or above

# 3. Install Storage user dependence system

### CentOS:


**Step1**: If the Git software is not installed on your equipment, please install Git first, otherwise you can ignore this step. If you cannot install through the command line, please use the local installation method, the recommended installation address is https://git-scm.com/.

```
yum install git -y
```


**Step2**: After installing the Git software, you need to download the CESS-Portal project from Github.

```
git clone https://github.com/CESSProject/cess-portal.git
```

**Step3**: This step is compiling, and running the build.sh (Linux) script file in the "install_ctl" folder, you can compile the project on the Linux system. After compiling, you can put the 'install_ctl' folder in your Linux environment, or you can work directly in this folder.

- Compile with script

```
cd cess-portal/install_ctl
```

- Run it on linux platform

```
sh build.sh
```

**Step4**: This step is the content of the configuration file of the one-click installation script, which aims to configure the storage user's information.


- please enter first

```
cd install_ctl
```

- Provide run permission

```
chmod 777 install-cessctl.sh
```

- Configure a one-click install script

```
vim install-cessctl.sh
```

**Step5**: In this step, you need to complete the storage user's profile information. The configuration unit explainsion is shown below, if you have any confusion about each unit. After the configuration, press the "ESC" key on the keyboard, enter: "wq", and then press "Enter". Next, you can start running the script to install.


```
boardPath: Absolute path, data dashboard location export results; if not defined, please export to:/etc/cess.d file.


cessRpcAddr: Chain interaction address.The current version have two CESS chain address : wss://testnet-rpc.cess.cloud/ws/ or wss://testnet-rpc1.cess.cloud/ws/


faucetAddress: you can leave the address of the faucet empty. this version of the faucet is not open at present, if you encounter an error in the operation of the faucet related instructions, it is normal "(it is recommended that you do not use the command" cessctl purchase free ")


idAccountPhraseOrSeed: Account secret key, used as the user's mnemonic when signing transactions.


walletAddress: The wallet public key address, the owner's ID of the file when uploading file metadata.
```


The configuration file information steps are very important, please be patient and fill in the information carefully!




**Operation Demonstration**:

You need to implement the file configuration according to the above template.

```
##Log information output directory
boardPath='/root'

##Cess chain communication address
cessRpcAddr='wss://testnet-rpc.cess.cloud/ws/' or 'wss://testnet-rpc1.cess.cloud/ws/'

##Faucet address
faucetAddress=''

##wallet private key
idAccountPhraseOrSeed='lazy funny invest opinion jaguar romance anger return glare flat lift clap'

##wallet public key
walletAddress='5AhdZVDwjFXpvbsTjHaXv2jqNos49zFFnb5K4A1hnzVSo1iR'

##The storage location of the file encryption password entered then uploading the file, using an absolute address
keyPath='/root/keypath'

##The path address to download the file, using an absolute address
installPath='/root/cessDownload'
```

start running!

```
./install-cessctl.sh
```


Congratulations, you have completed the preparation of CESS storage users, you can start to enjoy our storage services!


# 4. Storage User operation commands

### 4.1 Global Configuration Commands

Get the specific operation method of the command line

```
-h,--help
```

**Operation Demonstration**:

```
[root@iZbp18tsw8ozfwv5y1z6avZ install_ctl]# cessctl -h
Cess client is used by entering the command line

Usage:
  cessctl [command]

Available Commands:
  file        File commands use for implement related file function operate
  help        Help about any command
  purchase    Purchase commands use for implement all of related transaction function
  query       Query commands use for implement all of related find specific detail information

Flags:
  -c, --config string   Custom configuration file path, requires absolute path
  -h, --help            help for cessctl

Use "cessctl [command] --help" for more information about a command.
```

### 4.2 Get TCESS

In CESS- V0.4.0_alpha, you need to join CESS Discord to get TCESS token tokens for free.

- CESS Discord link: http://discord.gg/cess

## 5. Functionalities

### 1. Quering Storage Pricing

● Functionality: Quering the current storage price per GB of CESS network (TCESS/GB)

● command:

```
cessctl query price
```

**Operation Demonstration:**

```
# cessctl query price
2022/04/21 15:55:42 Connecting to ws://
[Success]The current storage price is:8.238399 TCESS/GB
```

### 2. Purchasing Storage Space

●  Functionality: acquiring storage space 

●  Command: 

After entering the "cessctl purchase storage" command, you need to add the storage space you want to purchase (unit: TCESS/GB) and the leasing time (unit: TCESS/month).

```
Cessctl purchase storage <quantity><duration>
```
**Operation Demonstration:**

Your purchase of storage space is successful! The purchase space unit is 1GB, and the space leasing time is 20 months.

```
# cessctl purchase storage 1 20
2022/04/21 16:05:14 Connecting to ws://
[Success]Buy space on chain success!
```

### 3. Quering Storage Space

●  Functionality: Quering the current storage space used, purchased storage space and remaining storage space available 

●  Command: 

```
cessctl query space
```

**Operation Demonstration:**

The enquery is successful, which shows the storage space purchased is: 3145728MB, the storage space used is: 24582MB, and the remaining space is: 3121146MB. You can use this action command to inquire your storage at any time.

```
# cessctl query space
2022/04/21 16:09:55 Connecting to ws://
———————————————————You Purchased Space———————————————————
                   PurchasedSpace:3145728(MB)
                   UsedSpace:24582(MB)
                   RemainingSpace:3121146(MB)
—————————————————————————————————————————————————————————
```

### 4. Uploading files

●  Functionality: uploading files 

●  Command: 

In the step of uploading files, after entering the "cessctl file upload" command, you need to add the path of chosen uploading file, the number of file backups (3 backups by default) and the secret key (you can decide whether the file is public or private)

```
cessctl file upload <filepath><backup>

[Warming] Do you want to upload your file without private key (it's means your file status is public)?
You can type the 'private key' or enter with nothing to skip it: <private key>
```

**Operation Demonstration:**

```
# cessctl file upload /root/test.txt 3 1
[Warming] Do you want to upload your file without private key (it's means your file status is public)?
You can type the 'private key' or enter with nothing to skip it: ****************
2022/04/21 16:42:38 Connecting to ws://

File meta info upload:success! ,fileid is:1517061233797238784
[██████████████████████████████████████████████████]100%         1/1
[Success]:upload file:/root/test.txt successful!
```

### 5. Quering File information

●  Functionality: Quering file information or file list 

●  Command: 

```
cessctl query file
```

**Operation demonstration:**

```
# cessctl query file
No parameter query, return a list of all files
2022/04/21 16:51:24 Connecting to ws://
1508613791951097856
1514438232262053888
1514771263174742016
1517061233797238784
```

In this operation, you can inquire about the file list without selecting specific file information. If you want to inquiry the file information of a specific file, you can use the following operation command

Add "fileid" after the operation command, you will be able to inquire about the file information
```
# cessctl query file 1517061233797238784
2022/04/21 16:55:06 Connecting to ws://
———————————————————File Information———————————————————
                  Filename:test.txt
                  Public:true
                  Filehash:33d00beb6ddaf0d7dc0e558366a73f7bf2088f8c7b685a9a2c030cf4e1d1ca21
                  Backups:3
                  Filesize:1
                  Downloadfee:0
```

### 6. Downloading file

●  Functionality: downloading file 

●  Command: 

After uploading files, you can verify whether your file has uploaded successfully by downloading it, or you can download your file for modification or any other operation.

```
cessctl file download <fileid>
```

**Operation Demonstration：**

```
# cessctl file download 1517061233797238784
2022/04/21 16:58:39 Connecting to ws://
[██████████████████████████████████████████████████]100%         1/1
[OK]:File 'test.txt' has been downloaded to the directory :/root/installpath/test.txt
```
Congratulations on successfully downloading your file! This is your file "test.txt" on the CESS storage network.

### 7. Deleting file

●  Functionality: deleting file 

●  Command: 

```
cessctl file delete <fileid>
```

**Operation Demonstration:**

```
# cessctl file delete 1517061233797238784
2022/04/21 17:02:57 Connecting to ws://
[OK]Delete fileid:1517061233797238784 success!
```

Congratulations, you have deleted the file!

### 8. Decrypting file

●  Function: Decrypt the files during download, please enter the absolute path of the file that needs to be decrypted 

●  Command: 

```
cessctl file decrypt <filepath>
```

**Operation Demonstration:**

```
# cessctl file download 1531274352681553920
2022/05/30 22:03:25 Connecting to ws://106.15.44.155:9948/...
[██████████████████████████████████████████████████]100%         1/1
[OK]:File 'test.jpg' has been downloaded to the directory :/root/installpath/test.jpg
[Warm]This is a private file, please enter the file password(If you don't want to decrypt, just press enter):
Password:
# cd /root/installpath/
# ls
test.jpg  test.txt
# cessctl file decrypt /root/installpath/test.jpg
Please enter the file's password:
>****************
[Success]The file was decrypted successfully and the file has been saved to:/root/installpath/test.jpg
```


Congratulations, you successfully decrypted the files, restored to the installPath in the configuration file and completed all the storage user function operations! 