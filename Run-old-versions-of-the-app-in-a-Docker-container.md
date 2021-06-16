Old versions of Ruby and Rails would not run on my machine. Here's how I made it work on Ubuntu 20.04 using Docker.

## To build

- git clone the repository
- install docker https://linuxize.com/post/how-to-install-and-use-docker-on-ubuntu-20-04/
- install mysql or mariadb and add ratings_test and ratings_development databases, and add a user who has privileges on these (called "ratings" in my examples). I didn't Dockerize this part of the system. Likely you already have this.
- add a `database.yml` and a `secrets.yml` file in config/
  - these can be based on the example files in `config/example`, but you need to change:
      - database username and password need to match what you picked above
      - database socket for all envs should be `/tmp/mysqld.sock`
      - in secrets.yml, change `Hasher` to `Digest::MD5.hexdigest(Digest::MD5.hexdigest(salt[0,15] + pass + salt[17,15]))`
- `docker build -t ratingstest .`
- This builds the docker image based on the specification in the Dockerfile. It takes a long time the first time you do it (it's going to install a load of packages in the container, but doesn't affect your host system), but shorter thereafter as it does some caching. It's still annoyingly slow, as we currently don't cache the bundle install results, because `bundle install` needs to be run after it copies over the repo...I'll figure out a fix for this later because this step could be made virtually instant for any changes that don't update the gems.

## To run tests

- `xhost +local:docker` important, to allow Docker to control your X display, necessary for the browser tests
- `docker run -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v /run/mysqld/mysqld.sock:/tmp/mysqld.sock -it ratingstest bash`
       - note: your `mysqld.sock` may be somewhere else than `/run/mysqld`. Try `find / -name mysqld.sock` to find it.
- This gives you a bash shell in your docker image, with mysql and X11 forwarded to sockets on your host machine
- `rspec spec/features/failures_spec.rb` to run a tiny section of the test suite (4 tests) that exercises the important moving parts (Firefox and mysql)
- if that works, `rspec spec/` # run all the tests, takes me 10-15 min

## To run the web app

- if you want to be able to log in without a password, one solution is to edit `authenticate!` in `app/models/user.rb`. Comment out the last few lines and have it just return `user`. Make sure not to commit this change to production...
- Add `-p 3000:3000` to your docker run command. This forwards local port 3000 to Docker's port 3000, where the Rails app runs by default in development mode.
- In the docker shell, run `rails server -b 0.0.0.0`
- Go to localhost:3000 in your browser