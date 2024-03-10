## Installing the docker module ##

The first step would be installing the docker module. Because of a [bug in the offical docker module](https://github.com/puppetlabs/puppetlabs-docker/issues/627) that makes containers with the `latest` tag redownload after every agent run, we forked the project and added a fix for that.

To install this version, please do the following:

On the puppet master, switch to root with `sudo su -` . If you already have the docker module installed, remove it with

`sudo puppet module uninstall puppetlabs-docker`

Clone our fork of the repository to a folder named docker:

```
cd /etc/puppetlabs/code/environments/production/modules
git clone https://github.com/ghomem/puppetlabs-docker-compat.git docker
chown -R deployment:deployment docker
```

and create a link pointing to it in the deployment home directory:

```
sudo ln -s /etc/puppetlabs/code/environments/production/modules/docker /home/deployment/docker
git config --global --add safe.directory /etc/puppetlabs/code/environments/production/modules/docker
# upgrade the version of puppetlabs-powershell
sudo puppet module upgrade puppetlabs-powershell --version 4.0.0
```
After this is done, we need to switch the branch of the repository to the one with our fix:

```
su - deployment
cd docker
git checkout puppetlabs_docker_issue_627_compat
# Exit from the deployment user
exit
# restart the puppet service as root
systemctl restart puppetserver.service
```
With that done, you can check that the module is indeed installed with the correct version, which should be `3.14.0`:

`sudo puppet module list | grep docker`

## Node declaration example for hello world docker ##

The node declaration of a simple docker-based hello world could be written as:

```puppet
node 'hello-world-node' {

  # this declaration allows for docker to manage its own firewall rules
  class { 'puppet_infrastructure::node_base' : firewall_strict_purge => false, firewall_ignore_patterns => ['docker'] }
  include passwd_common

  $app_domain = 'helloworld.domain.eu'
  $app_port   = '5007'
  $nameserver = '8.8.8.8'

  class {'docker':
    use_upstream_package_source => false,
    service_overrides_template  => false,
    docker_ce_package_name      => 'docker.io',
    dns                         => $nameserver,
  }

  # the application itself
  class { 'puppet_infrastructure::hello_world_docker': 
    myport   => $app_port,
    require  => Class['docker'],
  }

  # nginx reverse proxy frontend
  include puppet_infrastructure::nginx_base

  class { 'puppet_infrastructure::nginx_frontend':
    domain                  => $app_domain,
    frontend_sslprefix      => 'star.domain.eu',
    backend_hosts_and_ports => ["localhost:${app_port}", ],
    backend_protocol        => 'http',
    letsencrypt_certificate => true,
  }

  # Allow HTTP/HTTPS connections
  include puppet_infrastructure::firewall_addon_web

}
```

## Node declaration for a registry imported image ##

If you wish to import an image from registry, your node declaration would be written as:

```puppet
node 'docker-node' {

  # this declaration allows for docker to manage its own firewall rules
  class { 'puppet_infrastructure::node_base' : firewall_strict_purge => false, firewall_ignore_patterns => ['docker'] }
  include passwd_common

  $app_domain = 'myservice.domain.eu'
  $app_port   = '5007'
  $image      = 'registry.gitlab.com/myrepo/app1'
  $username   = 'user1'
  $token      = 'secret1'
  $nameserver = '8.8.8.8'

  class {'docker':
    use_upstream_package_source => false,
    service_overrides_template  => false,
    docker_ce_package_name      => 'docker.io',
    dns                         => $nameserver,
  }

  puppet_infrastructure::docker_container { 'my_app_1':
    image    => 'registry.gitlab.com/myrepo/app1',
    revision => '1.0',
    myport   => $app_port,
    myorigin => $app_domain,
    username => $username,
    token    => $token,
  }

  # nginx reverse proxy frontend
  include puppet_infrastructure::nginx_base

  class { 'puppet_infrastructure::nginx_frontend':
    domain                  => $app_domain,
    frontend_sslprefix      => 'star.domain.eu',
    backend_hosts_and_ports => ["localhost:${app_port}", ],
    backend_protocol        => 'http',
    letsencrypt_certificate => true,
  }

  # Allow HTTP/HTTPS connections
  include puppet_infrastructure::firewall_addon_web

}
```