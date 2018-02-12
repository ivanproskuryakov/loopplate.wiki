
#### SSH
```sh
cat ~/.ssh/id_rsa.pub | ssh root@*.*.*.* "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"

ssh -p 22 root@*.*.*.*
```