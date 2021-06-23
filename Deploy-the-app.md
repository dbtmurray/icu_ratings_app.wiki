# Deploying the ratings app

We use `capistrano` to handle deployment, but we need to do some setup ourselves.

create a directory for the apps: `sudo mkdir -p /var/apps/ratings/shared/config`

Add a file `config/database.yml`. Use the password for the ratings MySQL user, created in [Configure a new server](https://github.com/dbtmurray/icu_ratings_app/wiki/Configure-a-new-server).

```
production:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: ratings_production
  pool: 5
  username: ratings
  password: ***********
  socket: /var/run/mysqld/mysql.sock
  strict: false
```

Add `config/secrets.yml`. Copied this from the old server for now, though some things are going to have to change. E.g. we will need to access the www database over the network, instead of on localhost. It's not clear to me if we need google and mailgun credentials yet. Anyway, the file looks like this, with sensitive parts redacted:

```
www_db:
    host: 127.0.0.1
    database: www_production
    username: www
    password: *******
    encoding: utf8
  secret_key_base: ******
  hasher: "Digest::MD5.hexdigest(Digest::MD5.hexdigest(salt[0,15] + pass + salt[17,15]))"
  google_site_verification: ******
  mailgun:
    password: *******
    secret: *******
    public: *******
```