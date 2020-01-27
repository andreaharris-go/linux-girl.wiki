## This command shows the username last login.
```
# lastb
```

## This command shows the Ip address of activity insecure.
```
# awk '{print $1, $2, $3, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16}' \ 
/var/log/secure | grep "Failed password" | grep "invalid user"
```