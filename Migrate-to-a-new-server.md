# Migrate to a new server

In 2021 it was decided to upgrade the infrastructure the ratings machine ran on, for security and maintainability purposes. The old machine ran Centos 6, Ruby 2.2.1, and Rails 4.2.5, all of which were considered end-of-life several years ago. This page documents the steps taken for the upgrade.

We'll mostly follow the guide from [Setup a Server](https://github.com/sanichi/icu_www_app/wiki/Setup-a-Server) and [Migrate an Application](https://github.com/sanichi/icu_www_app/wiki/Migrate-an-Application) but a few things will work differently given we're on a different Linux distribution.

## Upgrade Ruby and Rails

This was the most involved part of the migration as the app was quite a few versions behind. [Upgrade Ruby and Rails](https://github.com/dbtmurray/icu_ratings_app/wiki/Upgrade-of-Ruby-and-Rails-2021)

## Provision a new server

DOC spun up a new Linode server running Ubuntu 20.04 with a user dmurray.

## Security stuff

Differs from previous advice

Ssh login is only by SSH key, and password is additionally needed for sudo.

Configured ufw firewall: `sudo ufw allow OpenSSH; sudo ufw enable`

Installed fail2ban: `sudo apt-get install fail2ban`. Left configuration at default.

## Install Ruby

- allow installing ruby from brightbox packages. rbenv is also an option but takes ages (an hour?...)
	- sudo apt-add-repository ppa:brightbox/ruby-ng
- sudo apt-get update
- install dependencies:
	- sudo apt-get install -y autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdm-dev software-properties-common ruby2.6 ruby2.6-dev

## Install and Configure Apache

https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04

sudo apt-get install -y apache2
sudo ufw allow 'Apache'
sudo ufw allow 'Apache Secure'

Apache config file is in /etc/apache2/apache2.conf: added `ServerName ratings2.icu.ie`. Skipped other config.

skipped vhost configuration as we are just intending to run the one site here right now.

create a directory for the apps: `sudo mkdir -p /var/apps/ratings`

## Install Passenger

https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/apache/install/oss/focal.html

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7`

`sudo apt-get install -y apt-transport-https ca-certificates`

`sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger focal main > /etc/apt/sources.list.d/passenger.list'`

`sudo apt-get update`

`sudo apt-get install -y libapache2-mod-passenger`

## Configure logrotate

Log rotation for the Rails app and for Apache. Add the following in a file /etc/logrotate.d/ratings:

```
/var/apps/ratings/shared/log/*log {
    compress
    daily
    dateext
    delaycompress
    missingok
    notifempty
    olddir old
    rotate 30
    sharedscripts
    postrotate
        touch /var/apps/ratings/current/tmp/restart.txt
    endscript
}
/var/log/apache2/*log {
    missingok
    notifempty
    sharedscripts
    postrotate
        systemctl reload apache2 > /dev/null 2>/dev/null || true
    endscript
}
```

`sudo mkdir -p /var/apps/ratings/shared/log`

## Install MariaDB

MariaDB is an open-source up to date MySQL fork and should be a drop-in replacement for MySQL.

https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04

`sudo apt-get install mariadb-server`

`sudo mysql_secure_installation` - say no to setting a new root password, yes to the other security questions (remove remote root access, remove anon users, remove test database)

- add a new database user `admin`, with a secure password. Saved the password in my password manager.

```
sudo mariadb
GRANT ALL ON *.* TO 'admin'@'localhost' IDENTIFIED BY '*********' WITH GRANT OPTION;
flush privileges;
exit
```

- skipped the step of setting the default encoding and collation. The modern versions of MariaDB use utfmb4 which should be fine for our purposes.

log back in as admin
`mariadb -uadmin -p`

create ratings user and database. Pick a new secure password

`GRANT ALL ON ratings_production.* to 'ratings'@localhost identified by '***********';`

Add privileges for LOAD DATA INFILE:

```
update mysql.user set File_priv = 'Y' where User = 'ratings';
flush privileges;
```

## Steps skipped from previous installation instructions

Skipped installing Linode-Longview - I don't think we were using this.

Skipped installing git, perl, python - system already has adequate versions

Skipped installing Redis - not needed for the ratings app, I think
