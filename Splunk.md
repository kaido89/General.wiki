```
curl -k https://splunk.**company**.com:8089/services/auth/login --data-urlencode username=**user** --data-urlencode password=**Pass**'
curl -k -H "Authorization: Splunk **Session Key** https://splunk.****.com:8089/
curl -k -H "Authorization: Splunk **Session Key** https://splunk.****.com:8089/servicesNS/**user**/**APP NAME**/search/jobs

````