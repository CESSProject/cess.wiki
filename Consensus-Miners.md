# 1. Introduction

CESS-Consensus is both the storage consensus and the scheduling server of the CESS storage ecosystem. In the CESS storage ecosystem, the development team innovatively designed a mechanism combining consensus and scheduling to ensure a secure and equitable network environment within the ecosystem. You can easily implement a series of consensus miner operations in a CESS network. Github consensus node repository link: https://github.com/CESSProject/cess-bootstrap

CESS-Consensus has the following features:

● An organic combination of consensus nodes and scheduling services

● Design a reasonable reward and punishment mechanism to motivate on-duty consensus nodes

● Perfectly randomly select the rotating consensus node mechanism to ensure the absolute fairness and justice of the consensus node network

● Scheduling service has been enabled

# 2. Consensus miner prerequisites

● Centos v7 or above

● Ubuntu v18.04 or above

● Smooth internet connection

● Public IP address

## 2.1 Binding the Stash Account and the Controller Account

You need to create two accounts in the CESS APPs. 

● Stash account: A wallet used for consensus miner staking, which requires one million TCESS of staking. This wallet is also used to receive consensus rewards.

● Controller account: A wallet used to pay transaction fees. It does not need to deposit a large amount of TCESS, but only 1 TCESS or more.

After the wallet registration, you need to open the CESS Apps, click "Staking" and enter "Account actions" interface, then click on "Stash" and start to create a Stash account.

![image](https://user-images.githubusercontent.com/99243833/171193541-6f9fe1e6-51f1-44ed-bbd3-5c28231ff117.png)

Selecting stash account and controller account, put "1,000,000 TCESS" as the value bonded. We recommend the second option "Stash account (do not increase the amount at stake)" as the payment destination for your consensus rewards.

![image](https://user-images.githubusercontent.com/99243833/171193576-e5bc5ce5-b89e-4ba3-b6ba-03c29f9fd81a.png)

## 2.2 Installation

<1> Code Clone

First, you need to switch to the root, and then clone the code to local. If you do not have git tools on your system, please use the local installation method. The recommended installation address is https://git-scm.com/.The working path here is /root

```
git clone https://github.com/CESSProject/cess-bootstrap.git

cd cess-bootstrap
```
<2> Obtaining CESS-Node

Please compile the latest version of CESS project: (https://github.com/CESSProject/cess#getting-started) and place the CESS-Node executable file afterward.

CESS-bootstrap/node (CESS-node executable file under cess/target/release)

<3> Obtaining Consensus

Please place the latest version of the Scheduler executable file under the CESS-Bootstrap/Scheduler directory.

<4> Modifying a Configuration File

In this step, you need to modify the configuration file information. The following is the configuration file description.

```
* RpcAddr: connection address of the CESS chain

* ServiceAddr: the oublic IP address of the host

* ServicePort: the startup port of the scheduler service, which can be customized

* DataDir: the path where the generated file of the scheduler service is mounted

* CtrlPrk: Wallets for paying transaction fees, which do not require a large amount of TCESS

* StashAcc: Wallet for staking, need one million TCESS of staking 

* NodeSecretKey: An account for CESS-Node generation and block validation, where you can create an account and use mnemonic
```

operation demonstration

Enter this command to modify the configuration file

```
vim /root/cess-bootstrap/scripts/config.sh
```

The page for modifying the configuration file is displayed, please fill in the file.

```
#------------------------------------------------#
# Please modify the scheduler configuration file #
#↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓#
# RPC address of CESS chain
RpcAddr="wss://testnet-rpc.cess.cloud/ws/"

# The ip address of this machine
ServiceAddr="127.0.0.1"

# The port of the scheduler service
ServicePort="8080"

# Scheduler data storage path
DataDir="/root/log/"

# Controller account mnemonic is used to pay transaction gas fee
CtrlPrk="hello cess hello cess hello cess hello cess hello cess"

# Stash account address need to have one million TCESS
StashAcc="cXjhFfHZtzWXrW1xB9n5s2xAZbNzFAaDyvoxF4wAdcu4U5VyA"

# Please modify the configuration file of cess-node #
#↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓#
#This account is used to generate and confirm blocks
NodeSecretKey="hello cess hello cess hello cess hello cess hello cess
```

<5> Installation

```
cd /root/cess-bootstrap/

sh cess_install.sh install
```

<6> Running Consensus Nodes

When you have done all the preparation works, you are ready to run your consensus node. Please ensure that the local port is open and the network is undisturbed.

If you want to start running the consensus node, you can run the following command:

- Run the consensus node

```
cess start
```

If you want to exit the consensus node, you can run the following command:

- Exit the consensus Node

```
cess stop
```

If you want to restart the consensus node, you can run the following command:

- Restarting a Consensus Node

```
cess restart
```

If you want to completely uninstall CESS-Bootstrap from your system, you can execute the following command:

- Uninstalling a Consensus Node

```
cess uninstall
```

# 3. Running Consensus Miner

## <1> Generate the Session Key

Run the following command on the node server:

```
curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933
```

The "result" field that returns the result is the Session Key, which will be used in subsequent operations.

## <2> Set Session Key

CESS Apps > Network > Staking > Account Actions > Session Key

Insert the Session Key generated just now

## <3> Becoming a Consensus Miner

CESS Apps > Network >Staking >Account Actions > Validate

Please click "Network", "Account Action", and then the "Validate" at the lower right corner.

Once you're done, follow this step: CESS Apps > Network > Staking > Waiting

The node has appeared on the node candidate list, waiting to be nominated

# 4. Consensus miner obtaining operations

## 4.1 Obtaining Rewards

Rewards should be collected within the time limit (84 era) will be frozen.

CESS Apps > Network > Staking > Payouts > Payout

After entering the "Payouts" interface, you can click "Payout" to initiate a payment. Any account can initiate a transaction.

# 5. Consensus miner Termination operations

## 5.1 Stop Consensus Node

CESS Apps > Network > Staking > Account actions > Stop

If you want to stop the consensus node, you can follow the above guide, go to the "Account Action" interface and click "Stop" to cool down the consensus node.

## 5.2 Eliminate Session Keys

CESS Apps > Developer > Submission

Please follow the steps above to open the CESS Apps, click "Developer", and enter "Extrinsics".

After entering the interface, choose to fill in your Controller account at "Using the selected account". Then select "session" at "Submit the following extrinsic", and select "purgeKeys()" in the space on the right.

Once done, you can click "Submit Transaction". Enter your password and click "Sign and Submit", and your Session Keys will be eliminated!

## 5.3 Unstaking

CESS Apps > Network > Staking > Account actions > Unbond funds

\You need to follow the above steps, enter the CESS Apps, click "Network"










