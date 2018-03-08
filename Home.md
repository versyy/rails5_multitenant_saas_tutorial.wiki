# Overview
This tutorial arose out of not finding a comprehensive starting point that pulled together many of the disparate features I keep returning to in trying to set up POC applications.  Mainly:

* Multi-tenanacy with [acts_as_tenant](https://github.com/ErwinM/acts_as_tenant)
* Authentication with [Devise](https://github.com/plataformatec/devise)
* Authorization with [CanCanCan](https://github.com/CanCanCommunity/cancancan)
* Role Based Permissions with [rolify](https://github.com/RolifyCommunity/rolify)
* Payments with [Stripe]() and [Payola]()
* Transactional email with [SendGrid]()

In addition, you can take a look at my [basic TDD rails configuration](https://github.com/versyy/rails5_multitenant_saas_tutorial/wiki/Basic-Configuration) I used for this project.

## Multi-tenancy
* install [acts_as_tenant](https://github.com/ErwinM/acts_as_tenant) gem ([db24211](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/db242110c594cc076e8a3980e658001388ae3b58))
* Add tenant model Account; for simplicity, I just use a scaffold approach ([be7553c](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/be7553c7a87bf658b6cec579f679db8292a02aaf))
```sh
bundle exec rails g scaffold Account name:string website:string --no-helper --no-assets
bundle exec rake db:migrate
# use rubocop to clean-up formatting
rubocop --auto-correct
```
* add basic account validation and testing ([8386d86](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/8386d86f2b6f4561bf457f9c8398d9eda1a77ede))
* add before_action to ApplicationController enforcing multitenancy where applicable ([0a76946](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/0a7694626225b48bc3e9dcf8d042f5a161def6b1))
* add Welcome page to root ([9095de6](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/9095de631db3b794319aa62e791817321fc78582))

## Authentication
* install [Devise](https://github.com/plataformatec/devise) gem ([a8bbafc](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/a8bbafc))
* add default Devise configuration ([71b051a](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/71b051a))
```sh
rails generate devise:install
```
* Configure environment/application_controller for Devise ([1ac9cc0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/1ac9cc0))
* add Users model with Devise capabilities ([957a5a0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/957a5a0))
* add Devise controllers; reformat for improved linting ([7be539b](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/7be539b))
```sh
bundle exec rails g devise:controllers users --controllers=passwords confirmations registrations sessions
```
* refactored devise controllers to support multitenancy ([674167d](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/674167d))
* add Devise views ([01d8766](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/01d8766))
* include Account creation in user registration ([057203c](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/057203c))
* update welcome#index with basic sign-in/sign-up/sign-up logic ([f90b49b](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/f90b49b))
* added additional fields when updating user details ([3ae0cbe](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/3ae0cbe))

## Authentication - Multi-Email Support

