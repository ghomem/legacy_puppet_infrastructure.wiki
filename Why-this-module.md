The puppet_infrastructure module is a front end for many typical Linux infrastructure use cases. Some of them are implemented directly whereas some others rely on Puppetforge modules. Sometimes features from the Puppetforge modules are exposed via wrapper classes with a simple interface.

We started working on this module because we needed, on one hand, to deal with heteregenous systems that have in common being Linux and needing to be secure and, on the other hand, to deal with multiple instances of each system type.

The module solves problems like providing a baseline secure configuration, centralizing management of users, automating backups, commoditizing local SMTP with Postfix, commoditizing NGINX reverse proxy configurations, managing firewalls and whitelists without causing disasters, among other things.

Check the [Feature list](Feature-list) for more details.