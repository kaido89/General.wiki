Cloud arsenal
```
https://github.com/toniblyx/my-arsenal-of-aws-security-tools
```

Website
```
Jim Browning
https://www.youtube.com/channel/UCBNG0osIBAprVcZZ3ic84vw/featured
```

Json to YAML
```
python -c 'import sys, yaml, json; yaml.safe_dump(json.load(sys.stdin), sys.stdout, default_flow_style=False)' < input.json > output.yaml
```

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

Python rest api
```
session = requests.Session()
payload = {"username": username, "password": password}
post_data = session.post(website_url + "/rest/token", data=json.dumps(payload))
try:
    token = post_data.json()['response']['token']
```

Python today
```
from datetime import datetime
today = datetime.now().date()
```

Bash
 
SCP command

```
scp -C -i ~/.ssh/PRIVATEKEY.pem -r ~/output ec2-user@IPADDRESS:/home/ec2-user/output/
```

Process Associated with port
```
sudo ss -tulpn
```
SED substitue a value inside a script
```
sed -i "s/OLD_STRING/NEW_STRING/g" SCRIPT.py
```

Curl
```
curl -k https://splunk.****.com:8089/services/auth/login --data-urlencode username=**User** --data-urlencode password=**Pass**
curl -k -H "Authorization: Splunk **Session Key** https://splunk.****.com:8089/
curl -X GET https://IPADRESS:8443/Jenkins -k
```
RSYNC
```
rsync -av -e "ssh -i ~/.ssh/privatekey.pem" --exclude=".*" ~/source/ root@IPAddress:/destination
```

Get IAM credential report 

```
#!/bin/sh
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content  | base64 -D

```

Get EC2 meta data

```
curl http://169.254.169.254/latest/meta-data
```

Boto3 handle code
```
session = boto3.Session(profile_name='',region_name='')
ec2 = session.client("ec2")
ec2["RouteTables"][0]['Routes']
```

CloudTrail watch
```
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=USERNAMEVALUE --profile kaido89
```

SSM store parameter
```
aws ssm put-parameter --name *name* --value *name_value*  --type SecureString
aws ssm describe-parameters
aws ssm get-parameter --name *name*  --with-decryption
aws ssm delete-parameter --name *name*
```

Assume role
```
response = client_sts.assume_role(RoleArn=arn, RoleSessionName=session_name)
boto3.Session(aws_access_key_id=response['Credentials']['AccessKeyId'], aws_secret_access_key=response['Credentials']['SecretAccessKey'], aws_session_token=response['Credentials']['SessionToken'], region_name='us-east-1')
```

Git revert previous change
```
git reset --soft HEAD~2
git push -u origin master --force
```

NMAP Discover Port Scan
```
nmap -Pn IPADDRESS
```

Create lambda layer
```
https://github.com/kaido89/AWS_All/blob/master/functions/create_lambda_layer
```

boto3 filters
```
client.describe_network_interfaces(Filters=[{'Name': 'group-id', 'Values': [sg_group_id]}], MaxResults=1000)
```

LDAP search
```
from ldap3 import Server, Connection, ALL, ALL_ATTRIBUTES, ALL_OPERATIONAL_ATTRIBUTES
user_list = ['kaido89']
server = Server('ldap.github.com', get_info=ALL)
conn = Connection(server, user="github\kaido89", password="kaido89Pass", auto_bind=True)
for user in user_list:
conn.search('dc=github,dc=com', '(&(objectclass=person)(mailNickname=' + user + '))', attributes=[ALL_ATTRIBUTES,ALL_OPERATIONAL_ATTRIBUTES])
```

Check AWS
```
https://forensicate.cloud/
```

OpenVAS
```
https://sadsloth.net/post/install-gvm-20_08-src-on-debian/
```