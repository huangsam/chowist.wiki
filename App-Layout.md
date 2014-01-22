Here's a listing of the app layout, with sweet n' nice descriptions:

    config/ - boot.rb initializes Rack instance for config.ru
    coverage/ - code coverage output
    lib/ - web controller logic
    log/ - New Relic output
    public/ - CSS, images, JS and favicon
    spec/ - unit tests
    views/ - all HTML content in HAML/ERB syntax
    .coveralls.yml - config for `bundle exec coveralls push`
    .travis.yml - configuration for how Travis CI should run
    Gemfile - defines gems for development, test and production
    Procfile - used for deploying app on Heroku or Foreman
    Rakefile - for running console and RSpec
    config.ru - used to configure `rackup` command