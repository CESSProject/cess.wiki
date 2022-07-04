# CESS storage user introduction

The storage users of CESS include C-users with file storage and sharing needs, web2 businesses and Web3 projects of any size.

# Storage users operation manual

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ecce6206-7fff-489a-5ea2-7b50c04f9f97"><h4 dir="ltr" style="line-height:1.3090909090909089;margin-top:12pt;margin-bottom:2pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1. What You Need:</span></h4><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:2.04;margin-top:12pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">A CESS wallet</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:2.04;margin-top:0pt;margin-bottom:12pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Computer with compatible configurations&nbsp;</span></p></li></ul><div dir="ltr" style="margin-left:0pt;" align="left">

Item | Parameter
-- | --
Recommended OS and Version | CentOS 8.2 version and higher

</div></b><!--EndFragment-->
</body>
</html>

## 2. Detailed Operation Steps

- Create a CESS wallet and claim TCESS

Please refer to the “Create a CESS Wallet” section above for creating a CESS wallet. Please join the miner-support sub-channel on [CESS Discord](http://discord.gg/cess) to receive TCESS (test tokens) to purchase storage space.

- Install Golang

Users can purchase space, upload and download files using the command lines below (install and run Go1.17 or higher). Set up the Go 1.17 with the following command line, or go to the [Golang official website](https://go.dev/doc/install) to install.

- Download Go:

``` shell
wget https://go.dev/dl/go1.18.3.linux-amd64.tar.gz
```

- Install Go:

``` shell
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.18.3.linux-amd64.tar.gz

export PATH=$PATH:/usr/local/go/bin

go version
```

## 3. Install git

``` shell
yum install git -y
```

## 4. Use Git to download CESS-Portal

``` shell
git clone https://github.com/CESSProject/cess-portal.git
```

## 5. Compile with script

Run the build.sh(Linux) script file in the "install_ctl" folder to compile. Move the 'install_ctl' folder in the Linux environment after compilation, or directly operate in this folder.

``` shell
cd cess-portal/install_ctl

export GO111MODULE=on

sh build.sh
```
Note: add export GOPROXY=https://goproxy.cn/ for users in mainland China.

## 6. Modify the configuration file 

``` shell
cd install_ctl 

chmod 777 install-cessctl.sh

vim install-cessctl.sh
```
Type in user information inside the single quotation ‘ ’ after entering "i". It is important to be precise when entering the information. Do not fill in more or fewer characters, nor change their orders. Press the ESC key on the keyboard after all modification is complete. Enter “:” , then enter "wq", and press Enter to proceed to the next step.

An example of configuration file modification is as follows:

``` shell
#Log information output directory
(In the process of uploading files, user can customize the path; if the path is undefined, it will default to: /etc/cess.d file)
boardPath='/root'

#Cess chain communication address
(CESS blockchain address: wss://testnet-rpc.cess.cloud/ws/)
cessRpcAddr='wss://testnet-rpc.cess.cloud/ws/'

#Faucet address
(Faucet address can be left empty. Faucet function is not available in this version. It is normal to encounter an error in the faucet-related 
Command and we recommend not to use the "cessctl purchase free" command.)
faucetAddress=''


#wallet private key
(Mnemonic phrase for wallet (12 words))
idAccountPhraseOrSeed='lazy funny invest opinion jaguar romance anger return glare flat lift ****'

#wallet public key
(Wallet address where the mnemonic phrase is provided during account 
creation step. Certain amount of TESS is required to be in the wallet.)
walletAddress='5AhdZVDwjFXpvbsTjHaXv2jqNos49zFFnb5K4A1hnzVSo1iR'

#The storage location of the file encryption password entered then uploading the file, using an absolute address
(Password will be saved to this path when a 16-digit password is set 
#during file upload.)
keyPath='/root/keypath'


#The path address to download the file, using an absolute address
(Fill in the path to download the file)
installPath='/root/cessDownload'

```

## 7. Install the storage user client

``` shell
./install-cessctl.sh
```

## 8. Command line operation guide

- Global command:

``` shell
-h,--help
```

- Operation demonstration: 

``` shell
# cessctl -h
Cess client is used by entering the command line


Usage:
cessctl [command]


Available Commands:

file File commands use for implement related file function operate
help Help about any command
purchase Purchase commands use for implement all of related transaction
function
query Query commands use for implement all of related find specific
detail information


Flags:
-c, --config string Custom configuration file path, requires absolute path
-h, --help help for cessctl


Use "cessctl [command] --help" for more information about a command.
```

### 1) Price inquiry

- Inquire about the current price of storage per GB on the CESS network (TCESS/GB)

``` shell
cessctl query price
```


- Operation demonstration:

``` shell
# cessctl query price
2022/04/21 15:55:42 Connecting to ws://
[Success]The current storage price is:8.238399 （TCESS/GB）
```
### 2) Purchase storage space

``` shell
cessctl purchase storage <quantity><duration>
```

Fill in <quantity> to indicate the size of storage space to purchase (unit: GB). Fill in the duration in <duration> (unit: month).

- Operation demonstration:

``` shell
# cessctl purchase storage 1 20
2022/04/21 16:05:14 Connecting to ws://
[Success]Buy space on-chain success!
```

Storage space purchased successfully! The purchased space is 1GB for 20 months.

### 3) Storage space lookup

- Lookup purchased storage space, used storage space, and remaining storage space (unit: MB).

``` shell
cessctl query space
```

- Operation demonstration:

``` shell
# cessctl query space
2022/04/21 16:09:55 Connecting to ws://
------------------------You Purchased Space--------------------------------
PurchasedSpace:3145728(MB)
UsedSpace:24582(MB)
RemainingSpace:3121146(MB)
------------------------------------------------------------------------------------------------------------------
```

Purchased space: 3145728 MB
Used storage space: 24582 MB,
Remaining space: 3121146 MB.

### 4) File upload

``` shell
cessctl file upload <filepath><backup>

[Warming] Do you want to upload your file without password (it means your file status is public)?
You can type the 'password' or enter with nothing to skip it: <password>
```
Fill in the path for file upload in <filepath>, fill in the number of file backup needed in <backup> (3 copies by default). Choose to set or not to set <password>: if choose not to set password, the uploaded file is set as public by default; to set a password, enter a 16-character password and it is saved to '/root/keypath' path by default .
 
- Operation demonstration:

``` shell
# cessctl file upload /root/test.txt 3
[Warming] Do you want to upload your file without password (it means your file status is public)?
You can type the 'password' or enter with nothing to skip it:
****************
Connecting to ws://

File meta info upload:success! ,fileid is:1517061233797238784
[██████████████████████████████████████████████████]100% 1/1

[Success]:upload file:/root/test.txt successful!

```


### 5）Specific file information lookup

``` shell
cessctl query file
```

- Operation demonstration:

``` shell
# cessctl query file
No parameter query, return a list of all files
Connecting to ws://
1508613791951097856
1514438232262053888
1514771263174742016
1517061233797238784
```
Use the following command to search for specific information of a file, add "fileid" after the command.

``` shell
cessctl query file 1517061233797238784
```

- Operation demonstration:

``` shell
# cessctl query file 1517061233797238784
Connecting to ws://
--------------------------File Information-------------------------------
Filename:test.txt
Public:true

Filehash:33d00beb6ddaf0d7dc0e558366a73f7bf2088f8c7b685a9a2c030cf4e1d1ca21
Backups:3
Filesize:1
Downloadfee:0
```

### 6) File download

Verify that files are uploaded successfully by downloading them back to confirm the name and content. Enter file name for download in <fileid>.

``` shell
cessctl file download <fileid>
```

- Operation demonstration:

``` shell
# cessctl file download 1517061233797238784
Connecting to ws://
[██████████████████████████████████████████████████]100% 1/1
[OK]:File 'test.txt' has been downloaded to the directory
:/root/installpath/test.txt
```

### 7) File deletion

``` shell
cessctl file delete <fileid>
```
Enter file name <fileid> to delete.

- Operation demonstration:

``` shell
# cessctl file delete 1517061233797238784
Connecting to ws://
[OK]Delete fileid:1517061233797238784 success!
```

### 8) File decryption

``` shell
cessctl file decrypt<filepath>
```

- Operation demonstration:

``` shell
# cessctl file download 1531274352681553920
Connecting to ws://
[██████████████████████████████████████████████████]100% 1/1
[OK]:File 'test.jpg' has been downloaded to the directory
:/root/installpath/test.jpg
[Warm]This is a private file, please enter the file password(If you don't want to
decrypt, just press enter):
Password:
# cd /root/installpath/
# ls
test.jpg test.txt
# cessctl file decrypt /root/installpath/test.jpg
Please enter the file's password:
>****************
[Success]The file was decrypted successfully and the file has been saved to:/root/installpath/test.jpg
```

