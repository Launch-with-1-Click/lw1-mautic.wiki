## Mautic

Mautic v1.2.3 for AMI.

## Platform

- Amazon Linux 2015.03.0
- httpd 2.4.x
- php 5.6.x
- mysql 5.6.x

## Log in via Web

- https://${public_hostname}
    - Administrator Login: admin / YOUR_INSTANCE_ID  

## Manage Service

### httpd process

```
service httpd (start|stop|status)
```

### mysql process

```
service mysqld (start|stop|status)
```

MySQL Admin Login: root / YOUR_INSTANCE_ID

## Administration

### How to use signed certificates ?

The moodle AMI provides https with Self-Signed-Certificates by default.
If you want to use your certificates, please replace like below steps.

1. Upload your pemset to an instance.
1. edit lines of /etc/httpd/conf.d/ssl.conf
    - SSLCertificateFile
    - SSLCertificateKeyFile
    - SSLCertificateChainFile(optional)
1. restart httpd by `service httpd restart`

### How to upgrade to latest version?

You can upgrade Mautic to latest version by CLI.

[Update Mautic manually - Mautic Community](https://www.mautic.org/community/index.php/292-update-mautic-manually/p1#p1153)

1. Please log in your instance via SSH. (user=ec2-user)
2. Change role to root.
    - `sudo -s`
3. Change current directory to /var/www/html.
    - `cd /var/www/html`
4. Detect latest version.
    - `sudo -u apache php ./app/console mautic:update:find -e prod`
6. Upgrade to latest version.
    - `sudo -u apache php ./app/console mautic:update:apply -e prod`