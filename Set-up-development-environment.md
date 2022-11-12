To get this working on a modern Ubuntu:

- git clone the repo

- install asdf to manage Ruby versions. https://asdf-vm.com/guide/getting-started.html#_2-download-asdf

- `asdf ruby install 2.6.10`

- cd to the root of the repo

- `asdf local ruby 2.6.10`

- `gem install bundler`

- `bundle install`

- this will fail a few times looking for you to install packages for `openssl`, `libmysql`, `build-essential` if you don't already have them 

- install mariadb

- create databases in mariadb: `create database ratings_test;` and `create database ratings_development;`

- add a user: `create user 'ratings'@'localhost' identified by 'password';

- give the user privileges on the databases: `grant all privileges on ratings_test.* to 'ratings'@'localhost';`, same for `ratings_development`

- create a `config/database.yml` based on `config/examples/database.yml` - socket file for me was at `/var/run/mysqld/mysqld.sock`

- run some tests: `rspec spec/features/failures_spec.rb`