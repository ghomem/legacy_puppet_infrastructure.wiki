[TOC]

# Introduction

This article documents an example where Let's Encrypt certificates are automatically managed via Puppet in an environment where the domain of the certificates is hosted at Digital Ocean.

# Module installation

In case you didn't install the `puppet-letsencrypt` module in the Puppet master installation, you can just install it with:

```
/opt/puppetlabs/bin/puppet module install puppet-letsencrypt --version 9.2.0
```

# Puppet node configuration

In order to install the Letsencrypt client on the Puppet node we need to declare the following Puppet resources:

* The Letsencrypt client
* The Puppet class that holds all of the SSL certificate declarations

Following is a Puppet declaration example:

```puppet
node 'puppet' {
  $etc_dir       = lookup('filesystem::etcdir')
  # The path to the file managed by Puppet which will contain the Digital Ocean API
  # to be used by letsencrypt to validate domain ownership and create the certificates
  $do_creds_file = "${etc_dir}/do_creds.ini"
  # The actual DO API token to be written to the file above
  $do_api_token  = lookup('puppet::letsencrypt_do_token')

  ( . . . )


  # this installs the Letsencrypt client and required dependencies
  class { 'puppet_infrastructure::letsencrypt_base_do':
    email               => 'email@angulosolido.pt',
    do_api_token        => $do_api_token,
    do_creds_file       => $do_creds_file,
    domains             => ['solidangle.eu']
    renew_cron_monthday => [5,10,15,20,25],
    automate_deployment => true,
  }

  # this class will contain all the SSL certificate declarations
  class { 'ssl_certificates':
    do_creds_file => $do_creds_file,
    require       => Class['puppet_infrastructure::letsencrypt_base_do'],
  }
}
```

# SSL Certificate creation

All the SSL certificates should be declared in the `ssl_certificates` class.

The SSL certificate wrapper class has the following mandatory parameters:

* `domain` - the SSL certificate domain
* `do_credential_path` - the path to the file that contains the DO API token

The following parameter is optional:

* `certificate_path` - sets a different certificate path from the domain if necessary, useful for wildcard certificates so we don't get a `*` in the file path.

Following is an example `ssl_certificates` declaration:

```puppet
class ssl_certificates (
  String $do_creds_file,
){
  # creates a wildcard certificate for '*.solidangle.eu'
  # in the following path: /etc/letsencrypt/live/star.solidangle.eu/
  puppet_infrastructure::letsencrypt_certificate_do { 'star.solidangle.eu'  : domain => '*.solidangle.eu',      do_credentials_path => $do_creds_file, certificate_path => 'star.solidangle.eu', include_root => true}

  # creates a certificate for 'domain.solidangle.eu'
  # in the following path: /etc/letsencrypt/live/domain.solidangle.eu/
  puppet_infrastructure::letsencrypt_certificate_do { 'domain.solidangle.eu': domain => 'domain.solidangle.eu', do_credentials_path => $do_creds_file}
}
```

After a certificate is created we must run the following script so the certificate files are copied over to the Puppet `extra_files` directory to be placed in the nodes:

<a  id="cert-script"></a>

```
CERT_NAME=domain.solidangle.eu
sudo cp /etc/letsencrypt/live/$CERT_NAME/privkey.pem /etc/puppetlabs/puppet/extra_files/ssl/$CERT_NAME-key.pem
sudo cp /etc/letsencrypt/live/$CERT_NAME/cert.pem /etc/puppetlabs/puppet/extra_files/ssl/$CERT_NAME.pem
sudo cp /etc/letsencrypt/live/$CERT_NAME/chain.pem /etc/puppetlabs/puppet/extra_files/ssl/$CERT_NAME-chain.pem
sudo chown puppet:puppet /etc/puppetlabs/puppet/extra_files/ssl/${CERT_NAME}*.pem
```

# Certificate renewal

By default the client is installed with a cronjob that will attempt to renew **all** the Letsencrypt certificates every 5 days and will only renew the ones that need to be renewed.

In case we want to manually renew the certificates we can run: `sudo certbot renew`

To check the amount of time until the expiration of a certificate run: `sudo certbot certificates --cert-name domain.solidangle.eu`

Following is an example output:

```bash
$ sudo certbot certificates --cert-name domain.solidangle.eu
Saving debug log to /var/log/letsencrypt/letsencrypt.log

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Found the following matching certs:
  Certificate Name: domain.solidangle.eu
    Domains:domain.solidangle.eu
    Expiry Date: 2022-08-15 16:26:28+00:00 (VALID: 88 days)
    Certificate Path: /etc/letsencrypt/live/domain.solidangle.eu/fullchain.pem
    Private Key Path: /etc/letsencrypt/live/domain.solidangle.eu/privkey.pem
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

Certificates are renewed **30 days** prior to the expiration date of the certificate as commented [here](https://community.letsencrypt.org/t/renew-letsencrypt-certificate/34677/2).

If a certificate is **renewed** execute the same script in the section [above](#cert-script) to move it to the Puppet `extra_files` directory.

# Certificate deletion

To remove certificates we can run the following command: `sudo certbot delete`

A prompt will appear listing all of the Letsencrypt certificates currently present on the server, from which we can choose to delete.

After deleting the certificates with `sudo certbot delete` we must manually remove the directory where the certificates reside so that we get no facter errors when running the Puppet agent. We can execute the following script to do so:

```
CERT_PATH=domain.solidangle.eu
sudo rm -r /etc/letsencrypt/live/$CERT_PATH
```
