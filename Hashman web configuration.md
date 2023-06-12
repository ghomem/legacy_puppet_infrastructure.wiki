I this article, we are going to see how to configure the hashman web interface with self signed certificates and mail notifications. The idea is to have a demo setup to demonstrate locally hashman capabilities without having to purchase a real domain or a real certificate.

# Pre-requisites #

* Having VM or container with a Puppet master configured as described in [Master Configuration](Master Configuration)
* This VM or container should be ping'able by fqdn (example: `ping puppet.mydomain.lan`)

# Configuring the hashman web interface with a self-signed certificate #

## Overview of the self-signed certificate configuration ##

In order to configure a self-signed certificate to be used with the hashman, we need to:

* Pretend we are a root CA (Certificate Authority), creating a private key and a CA certificate
* Create certificates for our domain, and sign them as root certificate authority
* Copy the relevant files to `/etc/puppetlabs/puppet/extra_files/ssl/` so they can be deployed by the puppet master
* Adjust the node declaration of the puppet master to include the `hashman_web` class, and run the agent

We will see how to perform this steps below. Before starting, you might want to create an specific directory to hold all the files we are going to create with:
```
mkdir self_signed_ssl_cert
cd self_signed_ssl_cert
```
## Creating the root CA (Certificate authority) files ##

Generate the root CA private key with:
```
# Please type a passphrase when asked and store it in a secure place
# This will generate the CARoot.key file in the current directory
openssl genrsa -des3 -out CARoot.key 2048
```

With the CA private key generated in the previous step, generate the CA Root certificate with:
```
# This will generate the CARoot.pem file in the current directory
openssl req -x509 -new -nodes -key CARoot.key -sha256 -days 3650 -out CARoot.pem
```

# Configuring the mail notifications #

TODO