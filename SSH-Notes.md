## Force password authentication
```bash
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no example.com
```
## Remove key from known_hosts
```
ssh-keygen -f "C:\Users\xxx\.ssh\known_hosts" -R "192.168.0.1"
# OR
ssh-keygen -f "/home/xxx/.ssh/known_hosts" -R "192.168.0.1"
```