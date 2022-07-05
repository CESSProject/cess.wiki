# Consensus miner introduction

☄️☄️☄️**Consensus Miner**☄️☄️☄️

Participants become candidate nodes by staking CESS tokens and have the role of maintaining the blockchain network enforced by the R²S mechanism. Nodes are rewarded with blocks after being elected as rotating consensus nodes and penalized for providing services that do not meet the network requirements.

☄️☄️☄️**Decentralized scheduling**☄️☄️☄️

Consensus nodes are responsible for generating blocks and providing scheduling services to get rewarded. The scheduling service initiates the cache service locally in a database and synchronizes the information on-chain to the database periodically. The network searches or indexes data from the database at first. If not found the data is synchronized on-chain automatically. 

# Consensus miner operation manual

- Official operation guide on Github: https://github.com/CESSProject/cess-bootstrap

## 1. Mining equipment preparation and CESS wallet 

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0b57c736-7fff-c989-c974-802715843738"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mining equipment configuration settings:</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Item | Parameter
-- | --
Recommended OS and Version | Ubuntu_x64 18.04 or higher /CentOS 7.0 or higher
CPU Core | ≥ 4
Memory (SGX encrypted memory) | ≥ 64 GB
Bandwidth | ≥ 5 M
Public network IP | required
Intel SGX Enable | required

</div></b><!--EndFragment-->
</body>
</html>

Note:

- The service CPU must support SGX (SoftwareGuardExtensions) technology and FLC (FlexibleLaunchControl). The BIOS must support Intel SGX, and must enable the Intel SGX option. Please refer to the server manufacturer's BIOS guide to enable SGX functionality. Set the 'Intel Memory Size' in the BIOS: the maximum is 37.5% of the total memory, and the minimum is 5G. Check out the CPU models that support SGX: [CPU models](https://ark.intel.com/content/www/us/en/ark/search/featurefilter.html?poductType=873).

- The machine must use a fixed public network IP. The traffic exit must be in the same network segment as the fixed public network IP. Execute the following command to confirm they are in the same network segment.

``` shell
curl ifconfig.co
```
Detailed instruction of operating system installation is not given here because different operating systems have different installation methods and some basic software packages may not be found. 

## 2. Create a CESS wallet account

- Storage miner needs to create two accounts 

  - Account 1 (Stash account): for consensus miner’s staking and it requires at least 1,000,001 TCESS.

  - Account 2 (Controller account): for paying gas fees and it requires at least 1 TCESS.

- Please refer to the CESS Wallet section above for creating a CESS wallet. Please join [CESS Discord](http://discord.gg/cess) miner support sub-channel to receive TCESS tokens for staking. 


- After the wallet account is created, navigate to [CESS official blockchain explorer](https://testnet-rpc.cess.cloud/explorer/#/explorer)). Choose Network, click Staking > Account Actions > Stash under Network

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1350.jpg)

- Select both Stash Account and Controller Account. 
Value bonded: 1,000,000 TCESS
It is recommended to select the second option Stash Account as the reward receiving account (do not increase the amount at stake), which means that mining income will not automatically add to staking.

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1351.jpg)

- Click Bond > Sign and Submit to link between the Stash Account and the Controller Account

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1352.jpg)

- Wallet is created successfully:

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1353.jpg)

## 3. Clone cess-bootstrap

- Clone cess-bootstrap with root privileges:

``` shell
su

cd /root/

git clone https://github.com/CESSProject/cess-bootstrap.git
```


- Enter the folder directory 

``` shell
cd /root/cess-bootstrap
```

## 4. Download executable files

### 1) Download the latest version of the cess-node executable. [Click here to download](https://github.com/CESSProject/cess/releases)

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1354.jpg)

- Move cess-node in the node directory

``` shell
mv /root/cess-node /root/cess-bootstrap/node/
```

### 2) Download the latest version of the Scheduler executable files. [Click here to download](https://github.com/CESSProject/cess-bootstrap/releases)

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1355.jpg)

- Move cess-bootstrap/scheduler in the scheduler directory

``` shell
mv /root/scheduler /root/cess-bootstrap/scheduler/
```

## 5. Modify the configuration file

- Execute the following command to enter the interface for modifying the configuration file. Enter “i” to fill in your specific file information inside the quotation“ ”. Press ESC key to exit when done, then press colon ":" and enter “wq” to return to the operation interface.

``` shell
vim /root/cess-bootstrap/scripts/config.sh
```

- Operation demonstration:

``` shell
#------------------------------------------------#
# Please modify the scheduler configuration file #
#↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓#
# RPC address of CESS chain
RpcAddr="wss://testnet-rpc.cess.cloud/ws/"


# The ip address of this machine
ServiceAddr="Public IP address"

# The port of the scheduler service
ServicePort=""（The service port of the scheduling service can be customized. Users can use "df -lh" command to mount your path which can be customized）


# Scheduler data storage path
DataDir="/root/log/"（DataDir: The path where the generated files of the scheduler service are mounted, recommended /root/log/）


# Controller account mnemonic is used to pay transaction gas fee
CtrlPrk="hello cess hello cess hello cess hello cess hello cess" (CtrlPrk: a wallet for paying transaction fees that doesn't require a lot of TCESS )



# Stash account address need to have one million TCESS
StashAcc="cXjhFfHZtzWXrW1xB9n5s2xAZbNzFAaDyvoxF4wAdcu4U5V"


#---------------------------------------------------#
# Please modify the configuration file of cess-node #
#↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓#
#This account is used to generate and confirm blocks
NodeSecretKey="hello cess hello cess hello cess hello cess hello cess"
(NodeSecretKey: The account used by cess-node to generate and confirm blocks, you can create an account at will and use its mnemonic)
```

## 6. Install cess-bootstrap

- operation command

``` shell
cd /root/cess-bootstrap/

sh cess_install.sh install
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1356.jpg)

## 7. Run the consensus node

``` shell
cess start
```

- Query cess-node process

``` shell
netstat -nlpt
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1357.jpg)

## 8. Become a candidate consensus node

### 1) Generate Session Key

``` shell
cd ..

curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933
```

The field in the quotation marks after "result" is the Session Key(the highlighted part), which will be used in subsequent operations. "localhost:9933" is the default port.

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1358.jpg)

### 2) Set up session key

- Navigate to [CESS blockchain explorer](https://testnet-rpc.cess.cloud/explorer/#/explorer), choose Network > Staking > Account Actions > Session Key

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1359.jpg)

- Fill in the Session Key in the red box

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1360.jpg)

- Click Sign and Submit 

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1361.jpg)

### 3) Become a validator

- Navigate to [CESS blockchain explorer](https://testnet-rpc.cess.cloud/explorer/#/explorer)，again click Network > Staking > Account Actions > 
Validate

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1362.jpg)

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1363.jpg)

- Enter “100” in Reward Commission Percentage, indicating that the reward will not be distributed to others.

- Select “No, block all nominations” in Allows New Nominations, indicating that no nominations will be accepted.

  - Again, click Sign and Submit

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1364.jpg)

- After completing the steps above, open the [blockchain explorer](https://testnet-rpc.cess.cloud/explorer/#/explorer) and click Network > Staking > Waiting to see that the node has appeared in the candidate node list.

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1366.jpg)

## 9. Rewards redemption for consensus node  

- Navigate to [blockchain explorer​​](https://testnet-rpc.cess.cloud/explorer/#/explorer): Network > Staking > Payouts > Payout

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1366.jpg)

- In Payouts, click Payout to initiate a payment. Any account can initiate a transaction.

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1367.jpg)

Note: Please claim the reward within 84 era (each era of the test network is 6 hours), and those who have not claimed the reward in this period will not be able to claim it.

## 10. Instruction for exiting consensus mining operation

- Execute the following command to stop the consensus mining operation. 

### 1) Cooling consensus

  - Navigate to blockchain explorer:  Network > Staking > Account Actions > Stop

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1368.jpg)

### 2) Clear session keys

- Blockchain explorer:  Developer > Submission

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1369.jpg)


 - Enter controller account in Using the Selected Account Controller. Then in Submit the At the Following Extrinsic, enter "session" and choose "purgeKeys()" in the box next to it.

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1370.jpg)

- Click Submit Transaction, enter password and click Sign and Submit to clear session
keys！

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1371.jpg)

### 3) Stake redemption

- Blockchain explore:  Network > Staking > Account Actions > Unbond Funds

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1372.jpg)


### 4) Stop consensus miner server

``` shell
cess stop
```

- Operation demonstration

![](https://github.com/heyworld88/learngit/blob/master/msg1504974419-1373.jpg)

## 11. Other operating instructions

- Restart the consensus node

``` shell
cess restart
```

- Uninstall consensus node

``` shell
cess uninstall
```

