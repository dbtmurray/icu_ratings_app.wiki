# Migrate to a new server

In 2021 it was decided to upgrade the infrastructure the ratings machine ran on, for security and maintainability purposes. The old machine ran Centos 6, Ruby 2.2.1, and Rails 4.2.5, all of which were considered end-of-life several years ago. This page documents the steps taken for the upgrade.

We'll mostly follow the guide from [Setup a Server](https://github.com/sanichi/icu_www_app/wiki/Setup-a-Server) and [Migrate an Application](https://github.com/sanichi/icu_www_app/wiki/Migrate-an-Application) but a few things will work differently given we're on a different Linux distribution.

## Upgrade Ruby and Rails

This was the most involved part of the migration as the app was quite a few versions behind. [Upgrade Ruby and Rails](https://github.com/dbtmurray/icu_ratings_app/wiki/Upgrade-of-Ruby-and-Rails-2021)

## Provision a new server

DOC spun up a new Linode server running Ubuntu 20.04 with a user dmurray.

## Install Ruby

- allow installing ruby from brightbox packages. rbenv is also an option but takes ages (an hour?...)
	- sudo apt-add-repository ppa:brightbox/ruby-ng
- sudo apt-get update
- install dependencies:
	- sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdm-dev software-properties-common ruby2.6 ruby2.6-dev

 