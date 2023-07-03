# New Node Configuration  
This procedure configures a new node. It is the same procedure for Ubuntu server and desktop.  

[TOC]

## Pre-Install

In the machine you want to configure:

* Firewall: permit ports 8140, 61614(mcollective) outbound.
* Run the code bellow, adapted to the instance type / provider:

```bash
sudo su -

CUSTOMER=mycostumer #PUT THE HIERA CUSTOMER NAME HERE OR LEAVE EMPTY FOR SINGLE TENANT MASTERS
MYHOSTNAME=$HOSTNAME #IN CASE YOU NEED TO HAVE A HOSTNAME DIFFERENT FROM THE ONE SET ON THE NODE CURRENTLY YOU CAN EDIT THIS
MYDOMAIN=mydomain.com # EDIT WITH THE DOMAIN NAME HERE
MYMASTER=puppet-master.mydomain.com #EDIT WITH THE MASTER HOSTNAME (FQDN)
SCRIPT=https://bitbucket.org/asolidodev/puppet_infrastructure/raw/stable/util/install-puppet-node.sh

cd /tmp
wget $SCRIPT
SNAME=`basename $SCRIPT`
chmod +x $SNAME
./$SNAME $MYHOSTNAME $MYDOMAIN $MYMASTER $CUSTOMER
```
Sign certificate on master:
```bash
sudo puppet cert sign NODENAME
```
With the `deployment` user, define an **Hello World** config for the new node on puppet master on `/etc/puppetlabs/code/environments/production/manifests/nodes/<NODENAME>.pp"`:
```puppet
node 'NODENAME' {
}
```
and apply the catalog on the node:
```bash
sudo /opt/puppetlabs/puppet/bin/puppet agent --test
```
You should then reboot the node and again apply the catalog to ensure everything is working as expected.

On typical initial configuration for the node would be:
```puppet
node 'NODENAME' {
  include puppet_infrastructure::node_base
  include passwd_common
}
```
**We should activate the puppet agent daemon unless we have a monitoring system such as Adagios configured to automatically execute it and monitor the return code:**
```bash
systemctl enable puppet.service
systemctl start puppet.service
```

## Node definition on puppet master
It's necessary to import puppet_infrastructure repository on puppet master to **/etc/puppetlabs/code/environments/production/modules** folder.
After that, it's crucial to properly position the node declaration for the machine within the /etc/puppetlabs/code/environments/production/manifests/nodes directory. It's strongly recommended to maintain a puppet file for each registered node that encapsulates its respective definition, even if no specific information is included, meaning the file could be left with an empty node declaration.

### Config example.

/etc/puppetlabs/code/environments/production/manifests/nodes/server/ubuntuserver01.pp
```puppet

# server node
node 'ubuntuserver01' {

  include puppet_infrastructure::node_base
  include passwd_common

}
```

/etc/puppetlabs/code/environments/production/manifests/nodes/desktop/ubuntudesktop01.pp
```
# desktop node
node 'ubuntudesktop01' {

  include puppet_infrastructure::node_base_desktop
  include passwd_common
  # necessary for CUPS broadcast to work
  firewall { "900 allow CUPS mDNS": proto => 'udp', dport => 5353,  action => 'accept', source => $::printserver }

}
```

### User Management
User management is done with the **/usr/local/<PREFIX>/bin/pp_auth.sh** command.

## MCO

At this point to do `sudo mco ping` from master after installing `puppet_infrastructure::node_base` we need to restart the MCO service:
```
systemctl restart mcollective.service
```

## Remove node from puppet

Run the following command in the puppet master:

```
puppet cert clean <node_name>
```

## Clean up node state

```
rm -rf /var/lib/puppet
```