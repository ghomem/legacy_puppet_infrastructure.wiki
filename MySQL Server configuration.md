# ** MySQL Server configuration ** #

This class manages a MariaDB server instance on a Ubuntu system. The server instance is configured with a root user that can only access from localhost, and two other users that can access from any host, who can only connect via SSL. These other users use the `ed25519` authentication plugin, requiring an `ed25519` password hash.

The class offers a high degree of customization by allowing the user to specify custom MariaDB and MySQL server configurations, and also by generating or using pre-existing SSL certificates.

## Parameters ##

  * `$root_pw`: The password for the MySQL root user. Required.
  * `$rw_user`: The username for the read-write user. Required.
  * `$rw_hash`: The `ed25519` password hash for the read-write user. Required.
  * `$ro_user`: The username for the read-only user. Required.
  * `$ro_hash`: The `ed25519` password hash for the read-only user. Required.
  * `$custom_mysqld_configs`: A hash of additional MySQL server configuration settings. Optional.
  * `$custom_mariadb_configs`: A hash of additional MariaDB server configuration settings. Optional.
  * `$generate_certificates`: A boolean flag to indicate whether SSL certificates should be generated. If false, it will use existing certificates. Default: `true`.

## Usage ##

A simple node declaration with this class would look like this:

```puppet
node 'data' {

  # IPs for client instances
  $safe_ip     = 'X.Y.Z.W'
  $gw_ip       = 'A.C.X.D'
  $metabase_ip = 'L.E.R.D'

  # strict SSH acces - apart from the ACL our office IPs can always connect
  class { 'puppet_infrastructure::node_base' : ssh_strict => true, ssh_acl => [], }
  include passwd_common

  # the users created here are MySQL server users not pre-assgined to any db
  # they are for the team to administer the server
  # the ed25519 hashes can be generated with this command
  # mysql -u root -p -e 'SELECT ed25519_password("reallyGoodPassword");'

  $my_ro_hash = 'this is the mariadb ed25519 hash of a read only user'
  $my_rw_hash = 'this is the mariadb ed25519 hash of a read write user'

  class { 'puppet_infrastructure::mysql_server': 
    root_pw => 'this is the password of a user that only works from localhost',
    rw_user => 'userrw',
    rw_hash => $my_rw_hash,
    ro_user => 'userro',
    ro_hash => $my_ro_hash,
  }

  # add firewall rule for specific IPs to be allowed
  firewall { '200 accept test1.example.com'    : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $safe_ip         }
  firewall { '200 accept test2.example.com'      : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $gw_ip           }
  firewall { '203 accept test3.example.com'  : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $metabase_ip     }


}
```


And this would be a node declaration with this class specifying custom configurations:

```puppet
node 'data' {

  # IPs for client instances
  $safe_ip     = 'X.Y.Z.W'
  $gw_ip       = 'A.C.X.D'
  $metabase_ip = 'L.E.R.D'

  # strict SSH acces - apart from the ACL our office IPs can always connect
  class { 'puppet_infrastructure::node_base' : ssh_strict => true, ssh_acl => [], }
  include passwd_common

  # lower memory configs because this is a staging machine
  $custom_mysqld_configs = {
      'innodb_buffer_pool_size' => '1G',
      'tmp_table_size'          => '32M',
      'max_heap_table_size'     => '32M',
      'query_cache_type'        => '1',
      'query_cache_size'        => '32M',
      'datadir'                 => '/storage/mysql',
      'sql_mode'                => 'ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION',
  }

  $my_ro_hash = 'this is the mariadb ed25519 hash of a read only user'
  $my_rw_hash = 'this is the mariadb ed25519 hash of a read write user'

  # the users created here are MySQL server users not pre-assgined to any db
  # they are for the team to administer the server
  class { 'puppet_infrastructure::mysql_server':
    root_pw               => 'this is the password of a user that only works from localhost',
    rw_user               => 'userrw',
    rw_hash               => $my_rw_hash,
    ro_user               => 'userro',
    ro_hash               => $my_ro_hash,
    custom_mysqld_configs => $custom_mysqld_configs,
    generate_certificates => false,
  }

  # add firewall rule for specific IPs to be allowed
  firewall { '200 accept test1.example.com'    : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $safe_ip         }
  firewall { '200 accept test2.example.com'      : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $gw_ip           }
  firewall { '203 accept test3.example.com'  : proto  => 'tcp', dport  => 3306,  action => 'accept', source => $metabase_ip     }

}
```

## Notes ##

  * This module supports Ubuntu 18.04 and later. For Ubuntu 18.04, you need to manually update the MySQL root user plugin before you can use the MySQL root user without `sudo`.

  * This class requires the mysql Puppet module, so ensure that it's installed in your master:
      `sudo puppet module install puppetlabs-mysql --verison 10.5.0`

  * If you set the `$generate_certificates` variable to `false`, make sure that you have your own ssl certificates in the master under /etc/puppetlabs/puppet/extra_files/ssl/db. the db/ directory must have puppet:puppet ownership and the ssl files inside it must have the right permission `0644`. If the `$generate_certificates` variable is not specifies, it defaults to true, in which case ssl certificates will be generated and self-signed.

  * When Configuring the clients, please remember that a copy of the ca.pem file needs to be present in the respective machine under /opt/puppet-infrastructure/etc

### Useful references ###

  * https://mariadb.com/kb/en/secure-connections-overview/
  * https://mariadb.com/kb/en/authentication-plugin-ed25519/