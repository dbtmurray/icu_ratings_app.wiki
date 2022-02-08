This page describes the admin work of installing and configuring the infrastructure that the Ratings app runs on: web servers, databases, etc.

## Provision a new server

DOC spun up a new Linode server running Ubuntu 20.04 with a user dmurray.

## Security stuff

Differs from previous advice

Ssh login is only by SSH key, and password is additionally needed for sudo.

Configured ufw firewall: `sudo ufw allow OpenSSH; sudo ufw enable`

Installed fail2ban: `sudo apt-get install fail2ban`. Left configuration at default.

## Install Ruby

- allow installing ruby from brightbox packages. rbenv is also an option but takes ages (an hour?...)
	- `sudo apt-add-repository ppa:brightbox/ruby-ng`
- `sudo apt-get update`
- install dependencies:
	- `sudo apt-get install -y autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdm-dev software-properties-common ruby2.6 ruby2.6-dev nodejs`
- install bundler:
        - `sudo gem install bundler`

## Create some directories for log files

`sudo mkdir -p /etc/apache2/logs/ratings`

`sudo mkdir -p /var/apps/ratings/shared/log`

## Install and Configure Apache

https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04

sudo apt-get install -y apache2
sudo ufw allow 'Apache'
sudo ufw allow 'Apache Secure'

Apache config file is in /etc/apache2/apache2.conf: added `ServerName ratings2.icu.ie`. Skipped other config.

Add a vhost file in /etc/apache2/sites-enabled/ratings.conf. Note that for now, it doesn't know that it will become ratings.icu.ie, and it doesn't support HTTPS. These to come later.

```
<VirtualHost *:80>
    # this will become ratings.icu.ie
    ServerName 139.162.157.165
    DocumentRoot /var/apps/ratings/current/public
    PassengerRuby /usr/bin/ruby2.6
    PassengerMinInstances 1
    CustomLog logs/ratings/access_log combined
    ErrorLog logs/ratings/error_log

    # Redirect all requests to the maintenance page if present
    ErrorDocument 503 /system/maintenance.html
    RewriteEngine On
    RewriteCond %{REQUEST_URI} !\.(css|gif|jpg|png)$
    RewriteCond %{DOCUMENT_ROOT}/system/maintenance.html -f
    RewriteCond %{REMOTE_ADDR} !^109\.149\.83\.48
    RewriteCond %{SCRIPT_FILENAME} !maintenance.html
    RewriteRule ^.*$ - [redirect=503,last]

    # Allow compression on certain types.
    AddOutputFilterByType DEFLATE text/html text/css application/x-javascript
176.58.112.239
    <Directory /var/apps/ratings/current/public>
        #AllowOverride None
        #Order Allow,Deny
        Require all granted
	Options -Multiviews
    </Directory>

    # As recommended in Rails Assets Guide...
    <Location /assets/>
        # Use of ETag is discouraged when Last-Modified is present
        Header unset ETag
        FileETag None
        # RFC says only cache for 1 year
        ExpiresActive On
        ExpiresDefault "access plus 1 year"
    </Location>
# this will become ratings.icu.ie
RewriteCond %{SERVER_NAME} =139.162.157.165

# redirect http to https - disable until we have a SSL cert
#RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,NE,R=permanent]
</VirtualHost>
```

Install some apache modules: `sudo a2enmod rewrite`; `sudo a2enmod headers`; `sudo a2enmod expires`

Restart Apache: `sudo apache2ctl restart`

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
/etc/apache2/logs/ratings/*log {
    missingok
    notifempty
    sharedscripts
    endscript
}
```
## Install Perl modules

Perl is still needed for some things

`bin/export.pl` needed its shebang updated to point to `/usr/bin/perl`

`sudo cpan` and follow installation instructions, you can configure automatically in sudo mode

At the cpan prompt: `install YAML`, `install CAM::DBF` - you will need to enter your password several times


## Install MariaDB

MariaDB is an open-source up to date MySQL fork and should be a drop-in replacement for MySQL.

https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04

`sudo apt-get install -y mariadb-server libmariadb-dev`

`sudo mysql_secure_installation` - say no to setting a new root password, yes to the other security questions (remove remote root access, remove anon users, remove test database)

- add a new database user `admin`, with a secure password. Saved the password in my password manager.

```
sudo mariadb
GRANT ALL ON *.* TO 'admin'@'localhost' IDENTIFIED BY '*********' WITH GRANT OPTION;
flush privileges;
exit
```

- also add that permission for the client: in `/etc/mysql/my.cnf` under `client-server` add `local-infile=1`

- later we moved to having the database on a separate box - possibly that permission also needs to be added there to avoid errors like `Loading local data is disabled; this must be enabled on both the client and server sides.`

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

## Add deployment user

We're going to add a user called `deploy` which will not have superuser privileges but can update and run the ratings app.

`sudo adduser deploy`

- pick a secure password, recorded in my password manager

- added my public key in /home/deploy/.ssh/authorized_keys

`sudo chown -R deploy:deploy /var/apps/ratings`

Add an environment variable to `/home/deploy/.profile` and one to `/home/deploy/.bashrc`: `export RAILS_ENV=production`

## Check crontab and add path

As user `deploy`, run `crontab -l` - check that there are a bunch of scheduled tasks under a heading like

`# Begin Whenever generated tasks for: icu_ratings_app at: 2021-06-24 14:50:11 +0000`

These are generated by a Ruby gem called [Whenever](https://github.com/javan/whenever). You configure your schedule in `config/schedule.rb` and part of the deployment script is to convert that to crontab format and stick it in crontab.

Add an explicit path to the crontab: run `crontab -e`, add at the top `PATH=/usr/local/bin:/bin:/usr/bin`. If the path is wrong you will get errors in `ratings/current/log/cron.log` (maybe not until the next day) like `/bin/sh: 1: bundle: not found`. Basically it needs the path you get from running `which bundle`.
