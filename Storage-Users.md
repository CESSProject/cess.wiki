# Introduction

The storage users of CESS include C-users with file storage and sharing needs, web2 businesses and Web3 projects of any size.

## Storage users operation manual

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ecce6206-7fff-489a-5ea2-7b50c04f9f97"><h4 dir="ltr" style="line-height:1.3090909090909089;margin-top:12pt;margin-bottom:2pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1. What You Need:</span></h4><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:2.04;margin-top:12pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">A CESS wallet</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:2.04;margin-top:0pt;margin-bottom:12pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#494949;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Computer with compatible configurations&nbsp;</span></p></li></ul><div dir="ltr" style="margin-left:0pt;" align="left">

Item | Parameter
-- | --
Recommended OS and Version | CentOS 8.2 version and higher

</div></b><!--EndFragment-->
</body>
</html>

2. Detailed Operation Steps:  
- Create a CESS wallet and claim TCESS

Please refer to the “Create a CESS Wallet” in the section above for creating a CESS wallet. Please join the miner-support sub-channel on [CESS Discord](http://discord.gg/cess) to receive TCESS (test tokens) to purchase storage space.

- Install Golang

Users can purchase space, upload and download files using the command lines below (install and run Go1.17 or higher). Set up the Go 1.17 with the following command line, or go to the [Golang official website](https://go.dev/doc/install) to install.

Download Go:

``` shell
wget https://go.dev/dl/go1.18.3.linux-amd64.tar.gz
```

Install Go:

``` shell
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.18.3.linux-amd64.tar.gz

export PATH=$PATH:/usr/local/go/bin

go version
```

3. Install Git

``` shell
yum install git -y
```

4. Use Git to download CESS-Portal

``` shell
git clone https://github.com/CESSProject/cess-portal.git
```

5. Compile with script
Run the build.sh(Linux) script file in the "install_ctl" folder to compile. Move the 'install_ctl' folder in the Linux environment after compilation, or directly operate in this folder.

``` shell
cd cess-portal/install_ctl

export GO111MODULE=on

sh build.sh
```
Note: add export GOPROXY=https://goproxy.cn/ for users in mainland China.

6. Modify the configuration file 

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

7. Install the Storage User Client

``` shell
./install-cessctl.sh
```

8. Command Line Operation Guide

- Global command:

``` shell
-h,--help
```

Operation demonstration: 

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


