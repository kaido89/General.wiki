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

Python today
```
from datetime import datetime
today = datetime.now().date()
```