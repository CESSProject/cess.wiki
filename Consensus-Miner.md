# Introduction

Participants become candidate nodes by staking CESS tokens and have the role of maintaining the blockchain network enforced by the R²S mechanism. Nodes are rewarded with blocks after being elected as rotating consensus nodes and penalized for providing services that do not meet the network requirements.

Decentralized scheduling

Consensus nodes are responsible for generating blocks and providing scheduling services to get rewarded. The scheduling service initiates the cache service locally in a database, and synchronizes the information on-chain to the database periodically. The network searches or indexes data from the database at first. If not found the data is synchronized on-chain automatically. 

# Consensus Miner Operation Manual

Official operation guide on Github: https://github.com/CESSProject/cess-bootstrap

## 1. Mining Equipment Preparation and CESS Wallet 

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

- The service CPU must support SGX (SoftwareGuardExtensions) technology and FLC (FlexibleLaunchControl). The BIOS must support Intel SGX, and must enable the Intel SGX option. Please refer to the server manufacturer's BIOS guide to enable SGX functionality. Set the 'Intel Memory Size' in the BIOS: the maximum is 37.5% of the total memory, and the minimum is 5G. Check out the CPU models that support SGX: [link](https://ark.intel.com/content/www/us/en/ark/search/featurefilter.html?poductType=873).

- The machine must use a fixed public network IP. The traffic exit must be in the same network segment as the fixed public network IP. Execute the following command to confirm they are in the same network segment.

``` shell
curl ifconfig.co
```
Detailed instruction of operating system installation is not given here because different operating systems have different installation methods and some basic software packages may not be found. 

## 2. Create a CESS wallet account

Miner needs to create two accounts 

- Account 1 (Stash account): for consensus miner’s staking and it requires at least 1,000,001 TCESS.

- Account 2 (Controller account): for paying gas fees and it requires at least 1 TCESS.

Please refer to the CESS Wallet section above for creating a CESS wallet. Please join [CESS Discord](http://discord.gg/cess) miner support sub-channel to receive TCESS tokens for staking. 


After the wallet account is created, navigate to [CESS official blockchain explorer](https://testnet-rpc.cess.cloud/explorer/#/explorer)). Choose Network, click Staking > Account Actions > Stash under Network

