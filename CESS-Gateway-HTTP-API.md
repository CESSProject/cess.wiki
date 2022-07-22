# Introduction

CESS-Gateway is an interface for accessing CESS cloud storage services via HTTP using the REST API specification. Devs download the source code and place it on any server based on their needs. 

This written tutorial is using the Linux distribution Ubuntu system as an example, users of different systems are requested to change the corresponding instructions according to their respective systems. 

CESS-Gateway functions are available after the edit and deployment of source code.

**Gateway configuration requirements** 

Linux-amd64

Go1.16.5 or above
 
# Step one: Install the source code

## 1. Install the public library

``` shell
sudo apt upgrade -y && sudo apt install make gcc git curl wget vim util-linux -y
```

## 2. Set up Go language environment 

CESS-Gateway requires Go1.16.5 or above

Refer to the official Golang installation instructions for detailed instructions. Official [Golang](https://go.dev/)

 
- Download the go1.16.5.linux-amd64.tar.gz tarball and extract it to the /usr/local directory 

  - Operation command

``` shell
wget -c https://golang.org/dl/go1.16.5.linux-amd64.tar.gz -O - | sudo tar -xz -C /usr/local
```

- Add /usr/local/go/bin to your path

  - Operation command

``` shell
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc && source ~/.bashrc
```

- Confirm that the GO environment is suitable and has been added successfully

  - Operation command

``` shell
go version
```

- The deployment of the Gateway can be started if the Go version is shown as 1.16.5 and above in the previous step. A program named Gateway will be available to use after successfully executing this operation instruction. 

  - Operation command

``` shell
git clone https://github.com/CESSProject/cess-gateway.git

cd cess-gateway/

go build -o gateway cmd/main.go
```

# Step two: Gateway deployment instructions 

## 1. Wallet registration

Refer to the section on creating an account in “Account Introduction” for detailed instructions. 

## 2. Deposit to wallet 

In CESS-v0.4.0 beta version, join CESS Discord to get TCESS tokens for free. [Link](http://discord.gg/cess)


## 3. Purchase storage space 

- Enter the blockchain explorer, click "Developer" and then in the pop-up window click "Extrinsics" 

- In Submission, click "submit the following extrinsic" and select "filebank" in the drop down menu, then click "buySpace(spaceCount, leaseCount, maxPrice)" in the list on the right. 

- Fill in user information

  - ”using the selected account“：Select the previously registered wallet name

  - ”spaceCount: u128“: Fill in the unit of storage space to purchase, unit: GB

  - "leaseCount: u128": Fill in the subscription time of the purchased space here, unit: month 

  - "maxPrice: u128": Fill in the highest price that can be accepted when purchasing space, fill in “0” to accept all prices. 

- After filling in all information required, click "Submit Transaction" in the lower right corner, now you purchase the storage space successfully!

## 4. Configuration information

Name a configuration file as "conf.toml" and put it in the same directory as CESS-Gateway. The configuration content is shown below. 

``` shell
#The rpc address of the chain node
RpcAddr       = "wss://testnet-rpc0.cess.cloud/ws/"
​
#It not need fil this IP address, please keep this blank
ServiceAddr   = ""
​
#The port number on which the cess-gateway service listens
ServicePort   = "8081"
​
#Phrase or seed of for wallet account
AccountSeed   = ""
​
#Email address
EmailAddress = ""
​
#Must be a Email verification code
EmailPassword = ""
​
#Outgoing server address of SMTP service
EmailHost     = ""
​
#Outgoing server port number of SMTP service
EmailHostPort = 0
```

## 5. Deploy Gateway

``` shell
sudo chmod +x gateway

​sudo nohup ./gateway 2>&1 &
```

# Functions of gateway operation manual

## 1. User authorization

- Interface Description

The authorization interface is for generating user tokens.
The user enter an email address and verification code (the verification code should be 0 when uploading for the first time). CESS-Gateway will send a verification code If the email address is unauthorized. Upload the verification code again. CESS-Gateway generates a token and sends it to the mailbox, the token is valid for 30 days.
CESS-Gateway checks if the token has expired if the email address is authorized, and sends out a new token if it is expired.
 
- Request Method

``` shell
POST
```

- Request URL
 
``` shell
http://{ServiceAddr}:{ServiceAddr}/auth
```

- Request Header

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-efe8d61e-7fff-eb41-5174-7359961f7fd2"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
Content-Type | application/json

</div></b><!--EndFragment-->
</body>
</html>


- Request Body

``` shell
application/json
```

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-de6fce33-7fff-59e4-bdca-9f9db4f652de"><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
mailbox | your mailbox address
captcha | captcha received by mailbox

</div></b><!--EndFragment-->
</body>
</html>

- Responses

  - Response Schema

``` shell
application/json
```
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3bc080bb-7fff-e6fd-edb2-7cf50f372963"><div dir="ltr" style="margin-left:0pt;" align="left">

status code | structure | description
-- | -- | --
200 OK | code:200 msg:string data:string | msg Enum:["success","captcha has expired and a new captcha has been sent to your mailbox","A new token has been sent to your mailbox"] data Enum:["","token"]
400 Bad Request | code:400 msg:string | msg Enum:["HTTP error"，"Email format error"，"captcha error"，"Please check your email address and whether to enable SMTP service"]
500 Internal Server Error | code:500 msg:string | msg Enum: ["Server internal data error"，"Server unexpected error"]

</div></b><!--EndFragment-->
</body>
</html>

## 2. Upload File

- Interface description 

The PUT file interface allows users to store files in the CESS system.
Submit the file as form data and use the specific fields provided.

- Request method
``` shell
PUT
```

- Request URL

``` shell
http://{ServiceAddr}:{ServiceAddr}/{file name}
```
- Request Header

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e7a2df2b-7fff-0d3a-94ad-2ac03781ee5e"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
Authorization | token

</div></b><!--EndFragment-->
</body>
</html>

- Request Body

``` shell
multipart/form-data
```
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8f60c9f1-7fff-54a9-b48a-c374a2889b20"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
file | file[binary]

</div></b><!--EndFragment-->
</body>
</html>

- Responses

  - Responses Schema

``` shell
application/json
```

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0ca1acbf-7fff-a8ee-8c29-634870345cd0"><div dir="ltr" style="margin-left:0pt;" align="left">

status code | structure | description
-- | -- | --
200 OK | code:200 msg:string | msg Default:"success
400 Bad Request | code:400 msg:string | msg Default:"HTTP error"
401 Unauthorized | code:401 msg:string | msg Enum:["Unauthorized"，"token expired"]
403 Forbidden | code:403 msg:string | msg Enum: ["duplicate filename"，"not enough space"，"The file is in hot backup, please try again later."]
500 Internal Server Error | code:500 msg:string | msg Enum: ["Server internal data error"，"Server internal chain data error"，"Server unexpected error"]

</div></b><!--EndFragment-->
</body>
</html>

## 3. File Download

- Interface description

The get file interface is used to get files in the CESS storage system. The storage system only supports file download/upload by users themselves currently.
 
- Request method

``` shell
GET /"file name"
```

- Request URL

``` shell
http://{ServiceAddr}:{ServiceAddr}/{file name}
```

- Request Header

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0832b3dd-7fff-7033-2f11-ac4d0dd18087"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
Authorization | token

</div></b><!--EndFragment-->
</body>
</html>

- Responses

  - The response mode of the normal command return status

``` shell
application/octet-stream
```
  - The response mode of the abnormal return status

``` shell
application/json
```

- Exception error messages

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-78d4e214-7fff-aa73-4ae8-83487358bf07"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:10pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

status code | structure | description
-- | -- | --
400 Bad Request | code:400 msg:string | msg Enum:["HTTP error"，"This file has not been uploaded"]
401 Unauthorized | code:401 msg:string | msg Enum:["Unauthorized"，"token expired"]
403 Forbidden | code:403 msg:string | msg Enum: ["Token is not valid","Token expired"]
500 Internal Server Error | code:500 msg:string | msg Enum: ["Server internal data error"，"Server internal chain data error"，"Server unexpected error"]

</div></b><!--EndFragment-->
</body>
</html>

## 4. File Deletion 

- Interface description

File deletion interface to delete PUT files 

- Request method

``` shell
DELETE
```
- Request URL

``` shell
http://{ServiceAddr}:{ServiceAddr}/{file name}
```
- Request Header

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-dddd942c-7fff-ff53-c5c5-8b5e8f19df3f"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
Authorization | token

</div></b><!--EndFragment-->
</body>
</html>

- Responses 

It normally returns bytes streams directly

``` shell
application/octet-stream
```

  - Responses Schema

``` shell
application/json
```

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8180ceca-7fff-b3bb-2c37-6058ce4015ac"><div dir="ltr" style="margin-left:0pt;" align="left">

status code | structure | description
-- | -- | --
200 OK | code:200 msg:string | msg Default: "success"
400 Bad Request | code:400 msg:string | msg Default: "HTTP error"
401 Unauthorized | code:401 msg:string | msg Enum:["Unauthorized"，"token expired"]
404 Not Found | code:404 msg:string | msgDefault: "This file has not been uploaded"
500 Internal Server Error | code:500 msg:string | msg Enum: ["Server internal data error"，"Server unexpected error"]

</div></b><!--EndFragment-->
</body>
</html>

## 5. Recent Opened File History Display 

- Interface description

Displays the previous PUT files, and displays the 30 most recent opened files by default. This command supports the file search function.

- Request method

``` shell
GET /files
```

- Request URL

``` shell
http://{ServiceAddr}:{ServiceAddr}/files
```

- Request Header

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-df2c7a24-7fff-6a10-69e1-26672744c250"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | value
-- | --
Authorization | token

</div></b><!--EndFragment-->
</body>
</html>

- Query Parameters

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5414dfac-7fff-bd2d-0b00-fcbf523263e2"><h5 dir="ltr" style="line-height:1.68;background-color:#ffffff;margin-top:0pt;margin-bottom:2pt;padding:9pt 0pt 0pt 0pt;"></h5><div dir="ltr" style="margin-left:0pt;" align="left">

field | description
-- | --
size | type: default:30 Specifies the maximum number of uploads to return，up to 1000.
page | type: default:0 Specifies the number of puts on which page to return.

</div></b><!--EndFragment-->
</body>
</html>

- Responses

  - Responses Schema

``` shell
application/json
```

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-fbc64e49-7fff-2bf5-09f4-2328a24ace7d"><div dir="ltr" style="margin-left:0pt;" align="left">

status code | structure | description
-- | -- | --
200 OK | code:200 msg:string data:[]string | msg Default:"success" data:[file name list]
400 Bad Request | code:400 msg:string | msg Default: "HTTP error"
401 Unauthorized | code:401 msg:string | msg Enum:["Unauthorized"，"token expired"]
500 Internal Server Error | code:500 msg:string | msg Enum: ["Server internal data error"，"Server unexpected error"]

</div></b><!--EndFragment-->
</body>
</html>