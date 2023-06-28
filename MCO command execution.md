## Basic examples for testing


```bash

sudo mco ping
sudo mco ping -I node01
sudo mco shell run whoami
sudo mco shell run whoami -I 'node01'
sudo mco shell run whoami -I /node/
```

## Other examples

```bash

sudo mco inventory node01
# currently the following examples are not working
sudo mco rpc package update package=openssh-server -I 'node01'
sudo mco rpc package install package=nano -I 'node01'
sudo mco rpc package uninstall package=nano -I 'node01'
sudo mco rpc package uninstall package=nano -I 'node01'
sudo mco rpc service status service=httpd -I 'node01'
sudo mco rpc service stop service=httpd -I 'node01'
sudo mco rpc service start service=httpd -I 'node01'
```