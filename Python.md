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