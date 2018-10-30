Get IAM credential report 

```
#!/bin/sh
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content  | base64 -D

```

Assume role
```
arn = 'arn:aws:iam::' + account + ':role/' + role
response = client_sts.assume_role(RoleArn=arn, RoleSessionName=session_name)
session = boto3.Session(aws_access_key_id=response['Credentials']['AccessKeyId'], aws_secret_access_key=response['Credentials']['SecretAccessKey'], aws_session_token=response['Credentials']['SessionToken'], region_name='us-east-1')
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
Get policy on JSON format
```
session = boto3.Session(profile_name='',region_name='')
s3 = session.client("s3")
bucket_policy = s3.get_bucket_policy(Bucket=bucket_name)
policy = json.loads(bucket_policy['Policy'])
```