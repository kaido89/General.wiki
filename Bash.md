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
RSYNC
```
rsync -av -e "ssh -i ~/.ssh/privatekey.pem" --exclude=".*" ~/source/ root@IPAddress:/destination
```

Process Associated with port
```
sudo ss -tulpn
```
