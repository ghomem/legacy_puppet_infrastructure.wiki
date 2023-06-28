## Examples for testing


```bash

mco ping
mco ping -I node01
mco shell run whoami
mco shell run whoami -I 'node01'
mco shell run whoami -I /node/
```

## Surface security updates

Ubuntu
```bash

MYCMD=/usr/local/AS/bin/apt-update-surface.sh
mco shell run "$MYCMD" -I 'gw-staging01'
mco shell run "$MYCMD" -I 'gw-staging02'
mco shell run "$MYCMD" -I 'issues-staging'
mco shell run "$MYCMD" -I 'smtp-staging01'
```

EL7
```bash

MYCMD=/usr/local/AS/bin/yum-update-surface.sh
mco shell run "$MYCMD" -I 'mailserver01'
mco shell run "$MYCMD" -I 'mailserver02'
```

## Other examples

```bash

mco inventory node01
# currently the following examples are not working
mco rpc package update package=openssh-server -I 'node01'
mco rpc package install package=nano -I 'node01'
mco rpc package uninstall package=nano -I 'node01'
mco rpc package uninstall package=nano -I 'node01'
mco rpc service status service=httpd -I 'node01'
mco rpc service stop service=httpd -I 'node01'
mco rpc service start service=httpd -I 'node01'
```