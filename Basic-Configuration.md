## Overview
In case folks are wondering about my basic new rails app configuration, I prefer to jump straight into a TDD setup with:
In addition, I have captured my [basic configuration](https://github.com/versyy/rails5_multitenant_saas_tutorial/wiki#setup), which includes:
* Automatic testing with [Guard](https://github.com/guard/guard)
* Code linting with [CodeClimate](https://codeclimate.com)
* Continuous integration with [Travis-CI](https://travis-ci.org)
* Deployment and hosting with [Heroku](https://heroku.com)

Take a look below and the step-by-step setup.

## Steps
To get started, we need to create a rails app.  I prefer to use postgres, rspec and straight javascript so I'll skip coffescript and the built-in test suite. ([321c02b](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/321c02b9367d90a91bc59d56d6066b41e21a9024))
```sh
rails new rails5_multitenant_saas_tutorial --database=postgresql --skip-coffee --skip-test
```
I also have a number of setup preferences (you may be able to skip these, however...)
* default .gitignore ([7b1d07d](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/7b1d07d1b206033ec6b968fdde7466561a8f1fb3))
* updated Gemfile structure ([d6bf47a](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/d6bf47a38439b6a7f41184418d3a745ec883edac)); just housekeeping...
* add rspec ([bb68460](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/bb68460082c078fc28736db1f07928377a4580d8)); after you add the gem, then run:
```sh
bundle install
bundle exec rails generate rspec:install
```
* configure rspec ([5ca1db1](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/5ca1db16debe7c9e625d94acfd6fa21563dae7ff));  mainly housekeeping again...
* add guard ([257c392](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/257c39242ddf8d4cb7ce679527df5e9f0d6ca128)) for TDD;  specifically configures both automatic running of rspec and rubocop checks
```sh
# ensure spring rspec binstub exists
spring binstub rspec
```
* add rubocop.yml config ([a7bca00](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/a7bca002a62d694d37e18a17059cc47d4a8654f6));  mainly housekeeping preferences...
* run rubocop first-pass clean-up with `bundle exec rubocop --auto-correct` ([8cc21f6](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/8cc21f66eae56cd99e9a8b8cd39a06676e0dbb10))
* rubocop clean-up ([6f555c0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/6f555c0410a814cf6e9c84c44e97ae799c430625)); housekeeping for a clean rubocop run
* setup Makefile & env; Using `example.env` as a sample, create a `.env` file.  After creating your `.env`, load it by typing `export $(xargs -a .env)` ([27e59e1](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/27e59e17e3e95221e86187217132027319ff0fcf))
* setup postgres with `make db-setup db:migrate` ([2e373ca](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/2e373ca89ecfe8351363afc44c03c3d3761d3b23))
* setup Travis-CI continuous integration; To do so:
    1. add a .travis.yml to the project ([e895f94](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/e895f94a4f8ee3a22d4d3cf22f7ecbc44cf165ea))
    2. Go to [Travis-ci](https://travis-ci.org/), create an account and link to your github repo.  It's free, as long as you are using a public repo
* setup CodeClimate for code maintainability and test coverage reporting
    1. Go to [CodeClimate](https://codeclimate.com), create an account and link to your GitHub repo.  It's free, as long as you are using a public repo
    2. add CodeClimate maintainability configuration to project ([c4866fe](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/c4866fe2bcfab89dd5f2f1b1fd6958f58397eca4))
    3. add CodeClimate test coverage to the project. Note: because you don't have any code yet, you won't have any test coverage reports in Code Climate ([e80f6a9](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/e80f6a92362ee8bc69acd799b8bc1d96c561669f))
* Add UUID usage for ID fields ([fd6b0be](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/fd6b0beae44ef8db81118e41cf05a569ac6390de))
* Add Heroku (assumes you have a [Heroku.com]c(https://heroku.com) account and the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
    1. create a `Procfile` and configure puma ([76501ae](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/76501ae31c1e708a4ec71d739758508da8690e73))
    2. add `app.json` for Heroku review apps ([]()) 
    3. create a heroku app and push the code
```sh
# set HOST_NAME to your heroku app name
heroku create
heroku config:set WEB_CONCURRENCY=2 RAILS_MAX_THREADS=4 DATABASE_CONNECTIONS=9 HOST_NAME=rmst-prod01
git push heroku master
```
* explicitely use database url for db connectivity ([]())