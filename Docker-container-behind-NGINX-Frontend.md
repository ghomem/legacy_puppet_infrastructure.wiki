### Direct container build ###
```puppet
class viral_web_docker ( $revision = 'master', $myorigin = '', $myport = '' )
{ 
    
  $deploydir = '/home/deployment/viral'
    
  # the repo is always up to date 
  vcsrepo { $deploydir:
    ensure   => latest,           
    revision => $revision,        
    provider => git,              
    source   => 'git://github.com/ghomem/viraly.git',
    require  => User['deployment'],
  } 

  # for the image to synchronize we need to delete it manually, after stopping the container
  # sudo service docker-viraly stop && sudo docker image rm viraly && sudo puppet agent --test
  docker::image { 'viraly':
    ensure      => present,
    docker_file => "${deploydir}/Dockerfile",
    docker_dir  => $deploydir,
    subscribe   => Vcsrepo[ $deploydir ],
  }

  # runs the container and creates service docker-viraly
  docker::run { 'viraly':
    image     => 'viraly',
    env       => [ "MYORIGIN=${myorigin}", "MYPORT=${myport}" ],
    ports     => [ "${myport}:${myport}" ],
    subscribe => Docker::Image[ 'viraly' ]
  }

}
```
## Import from registry ##

```puppet
class viral_web_docker_bin ( $revision = 'master', $myorigin = '', $myport = '', $username='', $token='' )
{

  $img_name = 'registry.gitlab.com/MYREPO/it/viral/master'

  docker::registry { 'registry.gitlab.com':
    username => $username,
    password => $token,
  }

  docker::image { $img_name:
    ensure    => present,
    image_tag => $revision,
  }

  # runs the container and creates service docker-viraly
  docker::run { 'viraly':
    ensure    => present,
    image     => $img_name,
    env       => [ "MYORIGIN=${myorigin}", "MYPORT=${myport}" ],
    ports     => [ "${myport}:${myport}" ],
    subscribe => Docker::Image[ $img_name ],
  }

}
```

## Node declaration example ##

```puppet
node 'viral2-staging' {

  # this declaration allows for docker to manage its own firewall rules
  class { 'is_puppet_base::node_base' : firewall_strict_purge => false, firewall_ignore_patterns => ['docker'] }
  include passwd_common
  include passwd_guests

  # previously created via hashman on puppet master
  is_puppet_base::user { 'deployment': myname => $::deployment_cname, myhash => $::deployment_pwd_hash, mykey => $::deployment_ssh_key }
    
  $app_domain = 'viral2.mydomain.net'
  $app_port   = '5007'
  $nameserver = '8.8.8.8'
 
  # we need to control the docker version
  $docker_ver = '5:20.10.3~3-0~ubuntu-focal'

  # the module uses firewall rules
  class { 'docker_install': nameserver => $nameserver, version => $docker_ver }
  
  # the application itself    
  class { 'viral_web_docker' : revision => '1.0.3', myorigin => $app_domain, myport => $app_port }
  
  # nginx reverse proxy frontend
    
  # bokeh uses websockets so we need extra configurations
  # http://nginx.org/en/docs/http/websocket.html
    
  $adhoc_config = [ "proxy_http_version 1.1;",
                    "proxy_set_header Upgrade \$http_upgrade;",
                    "proxy_set_header Connection \"upgrade\";" ]

  include is_puppet_base::nginx_base

  class {'is_puppet_base::nginx_frontend':
    domain                        => $app_domain,
    frontend_sslprefix            => 'star.staging.mydomain.net',
    backend_hosts_and_ports       => ["localhost:${app_port}", ],
    backend_protocol              => 'http',
    domain_backend_set_headers    => [ 'X-Real-IP $remote_addr', 'X-Forwarded-For $proxy_add_x_forwarded_for', 'Host $host' ],
    redirect_default              => false,
    decorate_naked                => false,
    security_headers              => true,
    proxy_locations_adhoc_config  => $adhoc_config,
  } 
  
  # firewall
  firewall { '200 HTTPS     ' : proto  => 'tcp', dport  => 443,   action => 'accept', }
  firewall { '200 HTTP redir' : proto  => 'tcp', dport  => 80,    action => 'accept', }
  
} 
```
## Docker install wrapper ##
```puppet
class docker_install ( $version = 'latest', $nameserver = '8.8.8.8' )
{

  # these are the packages not controlled by the module
  $docker_pkgs = [ 'docker-ce-cli', 'docker-ce-rootless-extras' ]

  package { $docker_pkgs: ensure => $docker_ver, require => Exec[ 'apt_update'] }

  # the module uses firewall rules
  class { 'docker': dns => $nameserver, version => $version }

}
```