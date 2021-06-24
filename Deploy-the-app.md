We use `capistrano` to handle deployment, but we need to do some setup ourselves.

## Add secrets

Some secrets (passwords, etc.) do not live in version control and need to get manually copied to the right place.

create a directory for the apps: `sudo mkdir -p /var/apps/ratings/shared/config`

Note `shared/log` was created in the server configuration, when configuring logrotate.

Add a file `config/database.yml`. Use the password for the ratings MySQL user, created in [Configure a new server](https://github.com/dbtmurray/icu_ratings_app/wiki/Configure-a-new-server).

Mysql socket might not be in the specified location (even if that file exists, it seems...). Check with `mysqladmin -u admin -p variables | grep socket`

```
production:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: ratings_production
  pool: 5
  username: ratings
  password: ***********
  socket: /run/mysqld/mysqld.sock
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

## Deploy with capistrano

Back on the development machine:

- update config/deploy/production.rb to point to the correct server and username
- first line of it is now `server "139.162.157.165", user: "deploy", roles: %w{web app db}`
- ensure your SSH public key is authorized for access as the `deploy` user, i.e. add it to `/home/deploy/.ssh/authorized_keys` if not 
- update `config/deploy.rb` to use the correct branch (rails-upgrade instead of master). Edit the branch line to be `set :branch, "rails-upgrade"`
- run `bin/cap production deploy:check`, hope to get lots of green check marks. If all green, it thinks it will work
- run `bin/cap production deploy`
    - warning that you are not deploying the master branch, that's OK


