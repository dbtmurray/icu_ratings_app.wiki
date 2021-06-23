# Server migration and upgrade 2021

In 2021 it was decided to upgrade the infrastructure the ratings machine ran on, for security and maintainability purposes. The old machine ran Centos 6, Ruby 2.2.1, and Rails 4.2.5, all of which were considered end-of-life several years ago. These page documents the steps taken for the upgrade.

We mostly follow the guide from [Setup a Server](https://github.com/sanichi/icu_www_app/wiki/Setup-a-Server) and [Migrate an Application](https://github.com/sanichi/icu_www_app/wiki/Migrate-an-Application) but a few things will work differently given we're on a different Linux distribution.

Started with [Update Ruby and Rails](https://github.com/dbtmurray/icu_ratings_app/wiki/Upgrade-of-Ruby-and-Rails-2021)

[Configured a new Ubuntu 20.04 server on Linode](https://github.com/dbtmurray/icu_ratings_app/wiki/Configure-a-new-server)

Time to [Deploy the application](https://github.com/dbtmurray/icu_ratings_app/wiki/Deploy-the-app)