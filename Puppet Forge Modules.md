# How to Check Versions and to Upgrade #
To validate currently instaled versions and module dependencies use following command (beware this does **not** show all the places where a module installed as dependency is used):

```bash

sudo puppet module list --tree
```

Upgrade *to the latest* is done with command:

```bash

sudo puppet module upgrade puppet-nginx
```
But we will usually want to upgrade to a specific (tested) version, so e.g. to upgrade puppet-nginx to 0.13.0:


```bash

sudo puppet module upgrade 'puppet-nginx' --version '0.13.0'

```

If we are not upgrading but instead installing from scratch we can also specify the version:

```puppet

sudo puppet module install 'elastic-elasticsearch' --version '6.2.2'
```


It is possible that an upgraded module changes its provisioner code, so to make sure that new code is used we should always restart puppetserver after a module upgrade:

```bash

sudo systemctl restart puppetserver.service
```
# puppetlabs-mysql
**Needed Version:** 8.0.0

**Justification**

On 2017 December was necessary to install the db02 mysql server.

On 2020 May required to upgrade to 8.0.0 to support mysql 8.x

# puppet-nginx #
**Needed Version:** 0.15.0

**Justification**

On 2020 December, we decided to upgrade **from version 0.13.0 to 0.15.0** because we had these failed dependencies for puppet-nginx:
```
Warning: Module 'puppetlabs-concat' (v6.2.0) fails to meet some dependencies:
  'puppet-nginx' (v0.13.0) requires 'puppetlabs-concat' (>= 3.0.0 <5.0.0)
Warning: Module 'puppetlabs-stdlib' (v6.4.0) fails to meet some dependencies:
  'puppet-nginx' (v0.13.0) requires 'puppetlabs-stdlib' (>= 4.22.0 <5.0.0)
```

# puppet-rsyslog #
**Needed Version:** 2.3.0

**Justification**

On 2018 July, we decided to install this module so that rsyslog could be used to send logs to an ELK server.

Please note that this module destroys all original rsyslog config files unless some hiera entries are added to avoid loosing existing logging configurations, as described in the **class puppet_infrastructure::timezone_syslog**.

# elastic-elastic_stack
**Needed Version:** 6.3.2

**Justification**

On 2018 July, we decided to install this stack of modules so that ELK server could be installed (class puppet_infrastructure::elk_server).

On 2021 Agust, we needed to update this module so we could update the module `puppetlabs-apt` to a newer version.

# elastic-elasticsearch
**Needed Version:** 7.0.0

**Justification**

On 2018 July, we decided to install this stack of modules so that ELK server could be installed (class puppet_infrastructure::elk_server).

On 2021 Agust, we needed to update this module so we could update the module `puppetlabs-apt` to a newer version.

# elastic-kibana
**Needed Version:** 6.3.1

**Justification**

On 2018 July, we decided to install this stack of modules so that ELK server could be installed (class puppet_infrastructure::elk_server).

On 2021 Agust, we need to update this module so we could update the module `puppetlabs-apt` to a newer version.

# elastic-logstash
**Needed Version:** 6.1.2

**Justification**

On 2018 July, we decided to install this stack of modules so that ELK server could be installed (class puppet_infrastructure::elk_server).

# puppet-openvpn
**Needed Version:** v8.1.0

**Justification**

v8.1.0
On 2019 March, we upgraded the module because 2 bugs were fixed:

* crl auto renewal broken with easyrsa 3.0
* consider the easyrsa version to trigger the renew crl command

And this version is now compatible with Ubuntu 18.04 Bionic

On 2020 October was necessary make some tweaks to support Ubuntu 20.04:
```
/etc/puppetlabs/code/environments/production/modules/openvpn/lib/facter/easyrsa.rb (line:15):

when %r{8|9|16.04|18.04|20.04}
```
```
/etc/puppetlabs/code/environments/production/modules/openvpn/spec/classes/openvpn_init_spec.rb (line:22):

when 'Ubuntu-20.04', 'Ubuntu-18.04', 'Ubuntu-16.04', 'CentOS-7', 'RedHat-7', 'Debian-8', 'Debian-9', %r{Archlinux}
```
```
/etc/puppetlabs/code/environments/production/modules/openvpn/metadata.json (line:29):

"18.04",
"20.04"
```

v7.4.0
On 2018 November, we decided to install this module so that we could easily deploy OpenVPN on a client's (**F**) bastion. This version doesn't currently support Ubuntu 18.04 so we need to make 2 tweaks:
```
/etc/puppetlabs/code/environments/production/modules/openvpn/manifests/params.pp (line:71):

'16.04', '18.04': {
```
and:
```
/etc/puppetlabs/code/environments/production/modules/openvpn/metadata.json (line:27):

"16.04",
"18.04"
```

This version (7.4.0) was installed on puppet-staging, so we decided to keep the same on production.

# thias-sysctl
**Needed Version:** 1.0.6

**Justification**

On 2018 November, we decided to install this module because it's used by module **puppet-openvpn**.

# puppet-posix_acl
**Needed Version:** 0.1.1

**Justification**

On 2019 September was necessary to allow the nagios user to execute the perl restricted command. An ACL for that user is a clean way that allows an exception to be opened without sudo access or generalized user permission.

# artberri-nvm 
**Needed version:** v1.1.1

On 2020 August to was necessary to automate NVM and NPM environment configuration for our new website to be managed.

# puppet-php
**Needed Version:** 7.1.0

**Justification**

On 2020 October was necessary to upgrade this module to support Ubuntu 20.04. So we moved from module mayflower-php (deprecated) to puppet-php. For this to work with EOL php version 5.6 we need to make a tweak:
```
/etc/puppetlabs/code/environments/production/modules/php/manifests/extension/config.pp (line:92):

# if $facts['os']['name'] == 'Ubuntu' and $zend != true and $name == 'mysql' {
  if $facts['os']['name'] == 'Ubuntu' and $zend != true and $name == 'mysql' and $php_api_version != '5.6' {
```

# puppet-zypprepo
**Needed version:** v2.2.2

On 2020 October was necessary to upgrade this module as a dependency of puppet-php v7.1.0.

# puppetlabs-apt
**Needed Version:** 7.7.1

**Justification**

On 2020 October was necessary to upgrade this module as a dependency of puppet-php v7.1.0. For this to work with Ubuntu 18.04/20.04 we need to make a tweak:
```

/etc/puppetlabs/code/environments/production/modules/apt/manifests/params.pp (line:113):

#          $ppa_package        = 'python-software-properties'
          $ppa_package        = 'software-properties-common'
```

On August 2021 was necessary toupgrade this plugin where was introduced support for `Ubuntu 20.04 LTS`

# puppet-prometheus
**Needed version:** v11.0.0

On February 2021 was necessary to accommodate the monitoring requirements from FHC.

# puppetlabs-yumrepo_core
**Needed version:** v1.0.7

On August 2021 was necessary to install this module as it was a new dependency of `elastic-elastic_stack` `v6.3.2`.

# puppetlabs-translate
**Needed version:** v1.2.0

On August 2021 was necessary to install this module as it was a new dependency of `puppetlabs-apt` `v7.7.1`.

# saz-ssh
**Needed version:** 4.0.0

On August 2021 was necessary to upgrade this module to version `4.0.0`

This version is needed in order to get this module working properly with `strict_variables = true` because it contains the following bug fix: 

https://github.com/saz/puppet-ssh/commit/33c41c8d78d23b9e7745e2fbd2a5471042ee9b34#diff-3a96111a37fd2b8040350f9cd913deae23871e4be3faeed0ce3974c0089d0af1

# saz-resolv_conf
**Needed version:** 5.0.0

On July 2022 it was necessary to install this module to control the nameservers used by a Linux instance while acting as a DNS client.

# puppetlabs-concat
**Needed version:** 4.2.1

**Justification**
It's a dependency of `puppet-nginx`, `puppet-openvpn` and `saz-ssh` that it stays at this version:

```
  'puppet-nginx' (v0.15.0) requires 'puppetlabs-concat' (>= 3.0.0 < 6.0.0)
  'puppet-openvpn' (v8.1.0) requires 'puppetlabs-concat' (>= 3.0.0 < 6.0.0)
  'saz-ssh' (v4.0.0) requires 'puppetlabs-concat' (>= 2.2.0 < 5.0.0)
```

# puppetlabs-stdlib
**Needed version:** 4.25.1

**Justification**
It's a dependency of `puppet-nginx`, `puppet-openvpn` and `saz-ssh` that it stays at this version:

```
  'puppet-nginx' (v0.15.0) requires 'puppetlabs-stdlib' (>= 4.22.0 < 6.0.0)
  'puppet-openvpn' (v8.1.0) requires 'puppetlabs-stdlib' (>= 4.25.0 < 6.0.0)
  'saz-ssh' (v4.0.0) requires 'puppetlabs-stdlib' (>= 4.24.0 < 5.0.0)
```