# Notes from upgrading the ratings app

It's not expected that anyone will have to follow these steps again, but some of the process may be useful for upgrading other apps.

Key advice: upgrade one minor version of Rails at a time, and one minor version of Ruby at a time, and fix failing tests and deprecation warnings each time. If you have the choice, upgrade Ruby first, so you're always on the newest version of Ruby that will run the current Rails app.

The app previously ran on Ruby 2.2.1 and Rails 4.2.5. These versions were too old even to build reliably on modern OSes, so a first stage was to get the app to run in a [Docker container](https://github.com/dbtmurray/icu_ratings_app/wiki/Run-old-versions-of-the-app-in-a-Docker-container).

## Before you start

- run tests in Ruby 2.2.1 (instructions for how I got all the tests working are in previous email, but it's in a Docker container running Ubuntu 16.04) and make sure everything passes.

- Occasionally the first Firefox test you run in any batch will fail with "Process unexpectedly closed with status 11". Likely an issue with Selenium or Geckodriver: this is still an issue after all the upgrades.

## Update to Ruby 2.3
- update apt install lines in Dockerfile
- docker build...
- docker run...
- runs fine with Rails 4.2.5
- bundler 1.17.3 compatible with this, and hopefully everything else
- update geckodriver, used 0.28 instead of 0.23 (update wget and tar lines in Dockerfile). later changed to 0.29

## Try to update to ruby 2.4
- same process
- This segfaults.

## Update rails to 5.0.2, staying on ruby 2.3
- update rails version in Gemfile
- run "bundle update"
- bundler will have some requirements it can't fill. need to fix by pinning earlier versions of gems as appropriate. This needs some trial and error, here's what I found useful:
	- probably fix anything relating to ruby version first, downgrade to versions that work on 2.3
	- railties, active{support|job|model|record} probably need to be exactly 5.0.2 to work with that version of rails. So anything that is asking for a different version of those should be downgraded or upgraded
	- couple of bundler issues to be aware of. Probably fixed in later bundler versions, but need 1.x to work with this version of rails.
		- bundler will happily try to install gems that require ruby 2.4+. need to check versions on rubygems to find latest that works with 2.3
		- bundler will show things that aren't a conflict, if it found at least one conflict. You need to check which of the issues shown is actually causing it.
	- Commit `337b350053c46e89ebfa3d0b686dd362dd6713dc` has a gemset that satisfied bundler. Needed pinned versions of 13 gems
- Rerun tests. Got 40 errors and several deprecation warnings
- most errors were actually fixed by updating geckodriver (see step way above) and adding `Capybara.server = :webrick` in rails_helper.rb
- fix deprecation warnings:
	- config.public_file_server easy rename
	- config.active_record.raise_in_transactional_callbacks deleted
	- before_filter -> before_action
		- one occurrence in the codebase
		- others were in cancan (found this by grepping /var/lib/gems). This gem is not maintained and not compatible with Rails 5.
                        - Cancancan seems to be a drop in replacement, replaced with cancancan ~1.7.
	- Lorem.words(1) -> Lorem.words(number: 1)
	- `Selenium::WebDriver::Chrome#driver_path= is deprecated` - could not find the root cause, hoping this will go away with later versions of selenium etc
	- replace chromedriver-helper gem with webdrivers
	- "#tables currently returns both tables and views. This behavior is deprecated and will be changed with Rails 5.1 to only return tables" - seems to be related to database_cleaner gem, but can't find the offending code. Suggestions that database_cleaner won't be needed in Rails 5.1.5 https://stackoverflow.com/questions/49246124/is-databasecleaner-still-necessary-with-rails-system-specs
	- replace sass-rails with sassc-rails.
- fix other migration issues:
	- ActionController::Parameters now returns an Object instead of a hash. to_query was what broke for me (broke pagination). Fixed by changing params to params.to_h (but, spoiler alert, this will break again in a later Rails...)
	- failing test "Tournament removing players players without any results or with only byes can be removed" - seems to be a Capybara bug, expect this will be fixed in later versions (nope, was fixed later in the first_rated_msec change)
	 - failing test relating to updating dates. This was a buggy test and worked because of some old Rails behaviour: commit 6b36edfa86c80169da87e8ff92fbe19ab56119f1
- after fixing gems, you should probably check in both Gemfile (which you edited) and Gemfile.lock (which bundler edited) to the git repo. This helps "bundle update" get to the most recent gems possible. I didn't always do this.

## Update Ruby to 2.4
- deprecation of Fixnum, replaced with Integer. Also updated icu_tournament with the same change and released a new version
- added `first_rated_msec` field to `models/tournament.rb` and updated a few tests, see `40570914e51224e28fd34bb75cb11d172f82ea6f` for details

## Update Ruby to 2.5, then 2.6
- syntax change for nested resources in config/routes.rb
- update rack-mini-profiler version
- Having some problems with 2.7 on Ubuntu 16.04 so switched here to updating Rails

## Update Rails to 5.1.7.
- Also required updating coffee-rails and nio4r (change pinned versions in Gemfile)
- pagination broke again. Fix in 3289bd1a8851b6d4cdcb5a7098e9445b1a9eceaa
- deprecation warnings on BigDecimal.new, related to mysql2. Sounds like still expected as of 2019. https://github.com/brianmario/mysql2/issues/925. Eventually went away in a later version, though.
- unpinned all pinned gems except sprockets (version 4.x not fully backwards compatible)

## Update Rails to 5.2.6
- deprecation warnings about unsafe strings being used in raw SQL, which will be disallowed in Rails 6. See https://github.com/rails/rails/issues/32995.
	- thousands of warnings in the test suite, but fortunately only a couple of occurrences, none of which really allowed SQL injection. Fixed by adding Arel.sql
	
## Update Rails to 6.0

- deprecation warning on update_attributes, changed to update
- config.i18n.raise_on_missing_translation doesn't work after all. Not needed in this app, commented it out

## Update Rails to 6.1
- couple more minor deprecation warnings
    - `errors[attribute] << message` needs to be changed to `errors.add(attribute, message)`
- database migrations need to have a version specified (found this out when deploying, not through the tests)
    - `sed -i 's/ActiveRecord::Migration/ActiveRecord::Migration[4.2]/g' db/migrate/*rb` is hopefully going to be good enough for us
- any .js files that contain ERB syntax need to be renamed to .js.erb (not clear if this is only in Rails 6 but it was only caught there)
