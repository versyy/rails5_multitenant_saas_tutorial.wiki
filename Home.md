# Overview
This tutorial arose out of not finding a comprehensive starting point that pulled together many of the disparate features I keep returning to in trying to set up POC applications.  Mainly:

* Multi-tenanacy with [acts_as_tenant](https://github.com/ErwinM/acts_as_tenant)
* Authentication with [Devise](https://github.com/plataformatec/devise)
* Role Based Permissions with [rolify](https://github.com/RolifyCommunity/rolify)
* Authorization with [CanCanCan](https://github.com/CanCanCommunity/cancancan)
* Payments with [Stripe]() and [Payola]()
* Transactional email with [SendGrid]()
* Activity history with [Paper Trail]()

In addition, you can take a look at my [basic TDD rails configuration](https://github.com/versyy/rails5_multitenant_saas_tutorial/wiki/Basic-Configuration) I used for this project.

## Multi-tenancy
* add [acts_as_tenant](https://github.com/ErwinM/acts_as_tenant) gem ([cf9e893](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/cf9e89382b055a3d02b099f2382e679648e717e5))
* Add Account as tenant model (for simplicity, I just use a scaffold approach) ([0a013c5](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/0a013c52ac301ba52a99be6b7e2f246aa08deedc))
```sh
bundle exec rails g scaffold Account company:string website:string --no-helper --no-assets
bundle exec rake db:migrate
# use rubocop to clean-up formatting
rubocop --auto-correct
```
* add factory_bot and faker gems and config; set up factory for Account model ([b3820f0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/b3820f0758436f3046e840d6827e78fcf746f500))
* add basic account validation and testing ([4fc065c](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/4fc065c7aa6bcbae626feefb401c086af4ff089e))
* add before_action to ApplicationController enforcing multitenancy where applicable ([a92b15e](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/a92b15e8e3bcaa7e6da69247650d7e0fd85c7ab1))
* add Welcome controller for homepage ([40acf6c](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/40acf6c6c6fc7e35592d844f6c2773d9998a9e3f))

## Authentication
* add [Devise](https://github.com/plataformatec/devise) gem ([d64365f](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/d64365f3e8d05d81b88287157e958838ad12b482))
* add default Devise configuration ([3ba2046](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/3ba204641267caca4bf097cb136e7071052bf4df))
```sh
rails generate devise:install
```
* Configure environment/application_controller for Devise ([fe394d0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/fe394d07f9208e9f17adfce4a9905e024d3b5b34))
* add Users model with Devise capabilities ([58a610b](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/58a610bb7610c7acee905fd7ddce30ab766c377d))
* Add basic User model specs ([d7ef6c7](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/d7ef6c7ca862705511e231ff7edb05ab94d32cb8))
* add Devise controllers; reformat for improved linting ([63383b0](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/63383b06ac3f561f96549a36ac75d5db97f8f489))
```sh
bundle exec rails g devise:controllers users --controllers=passwords confirmations registrations sessions
```
* refactored devise controllers to support multitenancy ([f62576a](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/f62576a2476b1bf79af01532b13253146c2b1c7d)
* add Devise views ([0d8ab58](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/0d8ab58a7c3a811d6428c6c5f93898fa84f02f94)
* include Account creation in user registration ([3de624d](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/3de624d33e6046f13616b501f314ba6b66ef8bd3)
* update welcome#index with basic sign-in/sign-up/sign-up logic ([ee2bfa5](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/ee2bfa5881bceebccaecf0b39e502a14af7c81d2)
* added additional fields when updating user details ([774fd70](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/774fd70c848a673a8f9c4f362366f00e896910a0)
* enforce user authentication by default ([21e7f19](https://github.com/versyy/rails5_multitenant_saas_tutorial/commit/21e7f19273e33a6e9f2a2c40a16a7a8a2058a183)

## Authentication - Multi-Email Support

