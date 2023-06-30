# Security updates: surface vs relevant #

We have support in puppet_infrastructure to help with two kinds of security updates:

* **surface security updates** -> we upgrade a list of selected packages that are specially exposed if there's a security vulnerability, for example openssh-server
* **relevant security updates** -> we upgrade packages with security issues above certain priority (low, medium, high...)

# Surface security updates #

TODO explain

# Relevant security updates #

The script that implements this feature searches updates on every package of a system and determines what updates are related to CVEs with High priority.

This feature is packaged inside **filesystem_apt** class and is added by default inside **node_base**.

Although the check is automatically executed via cron you can launch it manually (**this takes a long time**) with: 

```
sudo /usr/local/AS/bin/apt-check-updates.sh High | sudo tee /var/lib/apt-check-updates/list
```

To see the packages that need to be updated:

```
cat /var/lib/apt-check-updates/list

```

To update the packages:

* Use MCO from the puppet master by executing the following command: 

```
MYCMD='DEBIAN_FRONTEND=noninteractive apt-get install `cat /var/lib/apt-check-updates/list`'; mco shell run "$MYCMD" -I "<node_name>"
```

* or ssh into each machine and execute: 

```
sudo apt-get install -y `cat /var/lib/apt-check-updates/list`
```