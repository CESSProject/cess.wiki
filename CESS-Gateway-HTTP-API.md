# Introduction
## Great news: CESS gateway has been upgraded to CESS OSS! In the meantime, the team will stop maintaining the project (Gateway) after the release of CESS testnet-v0.5.3[Link](https://github.com/CESSProject/cess/wiki/CESS-OSS).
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

In CESS-v0.5.0 beta version, join CESS Discord to get TCESS tokens for free. [Link](http://discord.gg/cess)

## 3. Configuration information

Use gateway to generate configuration file templates directly in the current directory:

``` shell
sudo chmod +x gateway
./gateway default
```

The content of the configuration file template is as follows. You need to fill in your own information into the file. By default, the gateway uses conf.toml in the current directory as the runtime configuration file. You can use -c or --config to specify the configuration file Location.

``` shell
#The rpc address of the chain node
RpcAddr       = "wss://testnet-rpc0.cess.cloud/ws/"

#It not need fil this IP address, please keep this blank
ServiceAddr   = ""

#The port number on which the cess-gateway service listens
ServicePort   = "8081"

#Phrase or seed of for wallet account
AccountSeed   = ""

#Email address
EmailAddress = ""

#Must be a Email verification code
EmailPassword = ""

#Outgoing server address of SMTP service
EmailHost     = ""

#Outgoing server port number of SMTP service
EmailHostPort = 0
```

## 4. Purchase storage space 

There are five types of space packages, represented by 1 to 5.
- Package 1 means purchasing 10GiB space and the cost is 0;
- Package 2 means purchasing 500GiB space;
- Package 3 means purchasing 1TiB space;
- Package 4 means purchasing 5TiB space;
- Package 5 means that the purchased space exceeds 5TiB, and an integer greater than 5 needs to be specified;

**Buy space operation:**

```shell
./gateway buy [1,2,3,4,5] [6~]
```

## 5. Deploy Gateway

``` shell
sudo chmod +x gateway

sudo nohup ./gateway run 2>&1 &
```

## 6. Other usage guidelines for gateway

### Upgrade space package
The space package can only be upgraded from low-level to high-level, and cannot be downgraded.
Take the upgrade of package 1 to package 2 as an example:
```
./gateway upgrade 2
```

### Space Package Renewal
By default, the space package is only valid for 1 month, and each renewal will add a month of validity.
```
./gateway renewal
```

### View space package details
```
./gateway space
```

# Functions of gateway operation manual

## 1. User authorization

- Interface Description

The authorization interface is for generating user tokens.<br>
The user enter an email address and verification code (the verification code should be 0 when uploading for the first time). CESS-Gateway will send a verification code If the email address is unauthorized. Upload the verification code again. CESS-Gateway generates a token and sends it to the mailbox, the token is valid for 30 days.<br>
CESS-Gateway checks if the token has expired if the email address is authorized, and sends out a new token if it is expired.

- Request Method

``` shell
POST
```

- Request URL

``` shell
http://{ServiceIP}:{ServicePort}/auth
```

- Request Header


| field | value     |
| :-------- | :------- |
| `Content-Type` | `application/json` |


- Request Body

``` shell
application/json
```

| field   | value                       |
| :------- | :--------------------------- |
| `mailbox` | `your mailbox address`        |
| `captcha` | `captcha received by mailbox` |

 

- Responses

  - Response Schema

``` shell
application/json
```

| status code               | structure                       | description                                                  |
| :------------------------- | :------------------------------- | :------------------------------------------------------------ |
| `200 OK`                    | `code:200 msg:string data:string` | `msg Enum:["success","captcha has expired and a new captcha has been sent to your mailbox","A new token has been sent to your mailbox"] data Enum:["","token"]` |
| `400 Bad Request`           | `code:400 msg:string`             | `msg Enum:["HTTP error"，"Email format error"，"captcha error"，"Please check your email address and whether to enable SMTP service"]` |
| `500 Internal Server Error` | `code:500 msg:string`            | `msg Enum: ["Server internal data error"，"Server unexpected error"]` |

 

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
http://{ServiceIP}:{ServicePort}/{file name}
```
- Request Header

| field         | value |
| :------------- | :----- |
| `Authorization` | `token` |

 

- Request Body

``` shell
multipart/form-data
```

| field | value        |
| :----- | :------------ |
| `file`  | `file[binary]` |

 

- Responses

  - Responses Schema

``` shell
application/json
```

| status code               | structure           | description                                                  |
| :------------------------- | :------------------- | :------------------------------------------------------------ |
| `200 OK`                    | `code:200 msg:string` | `msg Default:"success"`                                         |
| `400 Bad Request`           | `code:400 msg:string` | `msg Default:"HTTP error"`                                     |
| `401 Unauthorized`          | `code:401 msg:string` | `msg Enum:["Unauthorized"，"token expired"]`                   |
| `403 Forbidden`             | `code:403 msg:string` | `msg Enum: ["duplicate filename"，"not enough space"，"The file is in hot backup, please try again later."]` |
| `500 Internal Server Error` | `code:500 msg:string` | `msg Enum: ["Server internal data error"，"Server internal chain data error"，"Server unexpected error"]` |


## 3. File Download

- Interface description

The get file interface is used to get files in the CESS storage system. The storage system only supports file download/upload by users themselves currently.

- Request method

``` shell
GET /"fileid"
```
> Each file has an identifier named 'fileid' in CESS, which can be obtained by the return value when uploading the file.

- Request URL

``` shell
http://{ServiceIP}:{ServicePort}/{fileid}
```

- Request Header

| field         | value |
| :------------- | :----- |
| `Authorization` | `token` |

 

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


| status code               | structure               | description                                                  |
| :----------------------------- | :----------------------- | :------------------------------------------------------------ |
| `400 Bad Request`           | `code:400 msg:string` | `msg Enum:["HTTP error"，"This file has not been uploaded"]` |
| `401 Unauthorized`          | `code:401 msg:string` | `msg Enum:["Unauthorized"，"token expired"]`               |
| `403 Forbidden`             | `code:403 msg:string` | `msg Enum: ["Token is not valid","Token expired"]`         |
| `500 Internal Server Error` | `code:500 msg:string` | `msg Enum: ["Server internal data error"，"Server internal chain data error"，"Server unexpected error"]` |

``` shell
curl -o {filename} -X GET -L URL/{fid}
```


## 4. File Deletion 

- Interface description

File deletion interface to delete PUT files 

- Request method

``` shell
DELETE
```
- Request URL

``` shell
http://{ServiceIP}:{ServicePort}/{fileid}
```
- Request Header

| field         | value |
| :------------- | :----- |
| `Authorization` | `token` |

 

- Responses 

It normally returns bytes streams directly

``` shell
application/octet-stream
```

  - Responses Schema

``` shell
application/json
```

| status code               | structure           | description                                                  |
| :------------------------- | :------------------- | :------------------------------------------------------------ |
| `200 OK`                    | `code:200 msg:string` | `msg Default: "success"`                                       |
| `400 Bad Request`           | `code:400 msg:string` | `msg Default: "HTTP error"`                                    |
| `401 Unauthorized`          | `code:401 msg:string` | `msg Enum:["Unauthorized"，"token expired"]`                   |
| `404 Not Found`             | `code:404 msg:string` | `msgDefault: "This file has not been uploaded"`                |
| `500 Internal Server Error` | `code:500 msg:string` | `msg Enum: ["Server internal data error"，"Server unexpected error"]` |

 

## 5. Recent Opened File History Display 

- Interface description

Displays the previous PUT files, and displays the 30 most recent opened files by default. This command supports the file search function.

- Request method

``` shell
GET /files
```

- Request URL

``` shell
http://{ServiceIP}:{ServicePort}/files
```

- Request Header

| field         | value |
| :------------- | :----- |
| `Authorization` | `token` |

- Query Parameters

| field | description                                                  |
| :----- | :------------------------------------------------------------ |
| `size`  | `type: default:30 Specifies the maximum number of uploads to return，up to 1000.` |
| `page`  | `type: default:0 Specifies the number of puts on which page to return.` |

- Responses

  - Responses Schema

``` shell
application/json
```
| status code               | structure                         | description                                                  |
| :------------------------- | :--------------------------------- | :------------------------------------------------------------ |
| `200 OK`                    | `code:200 msg:string data:[]string` | `msg Default:"success" data:[file name list]`                  |
| `400 Bad Request`           | `code:400 msg:string`               | `msg Default: "HTTP error"`                                    |
| `401 Unauthorized`          | `code:401 msg:string`               | `msg Enum:["Unauthorized"，"token expired"]`                   |
| `500 Internal Server Error` | `code:500 msg:string`               | `msg Enum: ["Server internal data error"，"Server unexpected error"]` |


## 6.View file status

- Request method

``` shell
GET /files
```

- Request URL

``` shell
http://{ServiceIP}:{ServicePort}/state/{fileid}
```

View file status (size, status, name).

- Responses

Response Schema: `application/json`

| status code               | structure                                   | description                                                  |
| :------------------------- | :------------------------------------------- | :------------------------------------------------------------ |
| `200 OK`                    | `code:200 msg:string data:{"Size","State","Names"}` | `msg data:{"Size","State","Names"}`        |
| `400 Bad Request`           | `code:400 msg:string `                   | `msg Default: "HTTP error"`                                  |
| `404 Not Found`             | `code:404 msg:string `                   | `msg Default: "Empty"`                                        |
| `500 Internal Server Error` | `code:500 msg:string `                   | `msg Enum: ["Server internal data error"，"Server unexpected error"]` |
