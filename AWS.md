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
s3 = session.resource('s3')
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

Add public key to ec2 instance
Stop instance
```
#cloud-config
cloud_final_modules:
- [ssh, always]
ssh_deletekeys: false
ssh_authorized_keys:
- ssh-rsa #### Public Key ###
```