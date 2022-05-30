# 1.Introduction
CESS-Portal is the client of the CESS storage ecosystem. Through the simple command-line operation of CESS-Portal, you can easily implement a series of operations such as purchasing space, querying space, uploading & downloading files, and querying file information on the Linux system. Github link: https://github.com/CESSProject/cess-portal

CESS-Portal has the following characteristics:
● Providing space storage services instead of single file storage
● High data security, Proxy Re-Encryption Mechanism achieves data encryption
● With efficient data retrieval and return, PoDR2 provides high-frequency data operations
● Supporting enterprise-level commercial storage, smart space management to allow ultra-large-capacity storage services

# 2.Prerequisites：

### Software Requirements
●  Centos system 
●  Go1.17 version or above
Recommended installation address: https://go.dev/doc/install 
●  Git language 

### Hardware Requirements
● Video memory 8GB or above

# 3. Store User Operation Process

### CentOS:

**Step1**: If the Git software is not installed on your equipment, please install Git first, otherwise you can ignore this step. If you cannot install through the command line, please use the local installation method, the recommended installation address is https://git-scm.com/.

`yum install git -y`

**Step2**: After installing the Git software, you need to download the CESS-Portal project from Github.

`git clone https://github.com/CESSProject/cess-portal.git`

Step3: This step is compiling, and running the build.sh (Linux) script file in the "install_ctl" folder, you can compile the project on the Linux system. After compiling, you can put the 'install_ctl' folder in your Linux environment, or you can work directly in this folder.

Compile with script
`cd cess-portal/install_ctl`

Run it on linux platform
`sh build.sh`

**Step4**: This step is the content of the configuration file of the one-click installation script, which aims to configure the storage user's information.

If you are not in the install_ctl folder, please enter first
`cd install_ctl`

Provide run permission
`chmod 777 install-cessctl.sh`

Configure a one-click install script
`vim install-cessctl.sh`

**Step5**: In this step, you need to complete the storage user's profile information. You need to implement the file configuration according to the above template. After the configuration, press the "ESC" key on the keyboard, enter: "wq", and then press "Enter". Next, you can start running the script to install.

'##The log file of the client's operation output, your operation results will be recorded in the output.log file under this file
boardPath='/root'

##The mailing address of the CESS chain
cessRpcAddr='wss://testnet-rpc.cess.cloud/ws/'

##tCESS pick-up tap address``
faucetAddress='http://xx.xxx.xx.xx:9708/transfer'

##Memo Seed for Wallet
idAccountPhraseOrSeed='lazy funny invest opinion jaguar romance anger return glare flat lift clap'

##wallet address
walletAddress='5AhdZVDwjFXpvbsTjHaXv2jqNos49zFFnb5K4A1hnzVSo1iR'

##If the file upload is encrypted, the password memo of the file will be saved here, and it can be created to the next directory of the existing folder.
keyPath='/root/keypath'

##The path address of the file download, the downloaded files will appear here, support to create the next level directory of the existing folder`
installPath='/root/cessDownload'

Operation Demonstration:

The configuration file information steps are very important, please be patient and fill in the information carefully!

boardPath: Absolute path, data dashboard location export results; if not defined, please export to:/etc/cess.d file.

cessRpcAddr: Chain interaction address, which is the address that interacts with the chain.

faucetAddress: Faucet address, the address where tokens are withdrawed from.

idAccountPhraseOrSeed: Account secret key, used as the user's mnemonic when signing transactions.

walletAddress: The wallet public key address, the owner's ID of the file when uploading file metadata.

`./install-cessctl.sh`

Congratulations, you have completed the preparation of CESS storage users, you can start to enjoy our storage services!



