# Overview
This tutorial arose out of not finding a comprehensive starting point that pulled together many of the disparate features I keep returning to in trying to set up POC applications.  Mainly:

* Multi-tenanacy with [act_as_tenant](https://github.com/ErwinM/acts_as_tenant)
* Authentication with [Devise](https://github.com/plataformatec/devise)
* Authorization with [CanCanCan](https://github.com/CanCanCommunity/cancancan)
* Role Based Permissions with [rolify](https://github.com/RolifyCommunity/rolify)
* Payments with [Stripe]() and [Payola]()
* Transactional email with [SendGrid]()

In addition, I have captured my [basic configuration](https://github.com/versyy/rails5_multitenant_saas_tutorial/wiki#setup), which includes:
* TDD setup with [Guard](https://github.com/guard/guard)
* Code linting with [CodeClimate](https://codeclimate.com)
* Continuous Integration with [Travis-CI](https://travis-ci.org)
* Integration with [Heroku](https://heroku.com)

## Basic Configuration
To get started, we need to create a rails app.  I prefer to use rspec and straight javascript so I'll skip coffescript and the built-in test suite. Oh, and postgresql is my DB of choice. ([321c02b](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/321c02b9367d90a91bc59d56d6066b41e21a9024))
```sh
rails new rails5_multitenant_saas_tutorial --database=postgresql --skip-coffee --skip-test
```
I also have a number of setup preferences (you may be able to skip these, however...)
* default .gitignore ([7b1d07d](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/7b1d07d1b206033ec6b968fdde7466561a8f1fb3))
* updated Gemfile structure ([d6bf47a](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/d6bf47a38439b6a7f41184418d3a745ec883edac)); just housekeeping...
* add rspec ([bb68460](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/bb68460082c078fc28736db1f07928377a4580d8)); don't forget to:
```sh
bundle install
bundle exec rails generate rspec:install
```
* configure rspec ([5ca1db1](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/5ca1db16debe7c9e625d94acfd6fa21563dae7ff));  mainly housekeeping again...
* add guard ([257c392](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/257c39242ddf8d4cb7ce679527df5e9f0d6ca128)) for TDD;  specifically configures both automatic running of rspec and rubocop checks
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
    2. add CodeClimate maintainability configuration to project ([1ee488f](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/1ee488f4def61cd39d18f0ed7f200d3dd01f0e1f))
    3. add CodeClimate test coverage to the project. Note: because you don't have any code yet, you won't have any test coverage reports in Code Climate ([202d849](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/202d84927acb66ef6a00ac153f174bbc7cc4112c))