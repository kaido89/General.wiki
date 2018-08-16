
Python parseargs

```
args = parser.parse_args()
parser.add_argument('-o', '--option', type=str, choices={'1', '2', '3'}, help="option")
parser.add_argument('-rn', '--role_name', type=str, help="Role option")
parser.add_argument('-a', '--accounts', type=str, choices={'1', '2', '3', '4'}, help="which account")
args = parser.parse_args()
args.accounts
args.option
```

Python pass as input
```
getpass.getpass("Enter your password: ")
```

Bash

Welcome to the Bash_Training wiki!
 
SCP command

```
scp -C -i ~/.ssh/PRIVATEKEY.pem -r ~/output ec2-user@IPADDRESS:/home/ec2-user/output/
```

SED substitue a value inside a script
```
sed -i "s/OLD_STRING/NEW_STRING/g" SCRIPT.py
```
Curl
```
curl -k https://splunk.****.com:8089/services/auth/login --data-urlencode username=**User** --data-urlencode password=**Pass**
curl -k -H "Authorization: Splunk **Session Key** https://splunk.****.com:8089/
```