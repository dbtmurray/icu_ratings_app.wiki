To get this working on a modern Ubuntu:

- git clone the repo

- install [asdf](https://asdf-vm.com/guide/getting-started.html#_2-download-asdf) to manage Ruby versions. 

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

- likewise `config/secrets.yml`. You may need to update the hasher to `hasher: "Digest::MD5.hexdigest(Digest::MD5.hexdigest(salt[0,15] + pass + salt[17,15]))"` - this maybe was meant to provide extra security through obscurity?

-  [Install firefox from apt](https://www.omgubuntu.co.uk/2022/04/how-to-install-firefox-deb-apt-ubuntu-22-04#:%7E:text=Installing%20Firefox%20via%20Apt%20(Not%20Snap)&text=You%20add%20the%20Mozilla%20Team,%2C%20bookmarks%2C%20and%20other%20data) rather than snap - I couldn't get rspec/capybara to work with my default firefox install although it should be possible, and Capybara worked fine outside of rspec. Shouldn't be necessary on other distros.

- run some tests: `rspec spec/features/failures_spec.rb`

- if they look good, run all the tests: `rspec spec/`