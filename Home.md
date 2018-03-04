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
* add basic account validation and testing ([27712e6](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/27712e6d04a141c5b9bd5f65e90e40922d7df0c1))
* add global Tenant/Account scoping ([8386988](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/83869886b5d5fb44632dc372ad5d7f3766ef26fc))

## Authentication
* install [Devise](https://github.com/plataformatec/devise) and [Devise-Multi_email](https://github.com/allenwq/devise-multi_email) gems ([cf52230](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/cf522300e089ebb33c23eddc4e03c1543b23e027))
* add default Devise configuration ([da29d68](da29d68a51d50a645ae0d471b2b27705b6d9ef0b))
```sh
rails generate devise:install
```
* 

