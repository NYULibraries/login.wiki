Follow the steps below to migrate old applications using [AuthLogic](https://github.com/binarylogic/authlogic), and specifically [authpds-nyu](https://github.com/NYULibraries/authpds-nyu), to now use [OmniAuth](https://github.com/intridea/omniauth) with [Devise](https://github.com/plataformatec/devise) and the [NYU Login application](https://github.com/NYULibraries/login).

## Remove Authlogic customization Authpds

- [ ] Remove from Gemfile:

```
gem 'authpds-nyu', github: 'NYULibraries/authpds-nyu', tag: 'v2.0.1'
```

- [ ] Delete the following line from `controllers/application_controller.rb`:

```
include Authpds::Controllers::AuthpdsController
```

- [ ] If your helpers use the following line delete it as well:

```
include Authpds::Helpers::Institution::UrlHelper
```

- [ ] Delete the `UserSession` model

- [ ] Delete the `UserSessionsController` controller

- [ ] Remove all references to UserSession in the code since Devise does not use this. Code changes may vary in each application. See section below for changes in testing.

- [ ] Remove `acts_as_authentic` from `User` model

```
acts_as_authentic do |c|
  c.validations_scope = :username
  c.validate_password_field = false
  c.require_password_confirmation = false
  c.disable_perishable_token_maintenance = true
end
```

- [ ] Remove `serialize :user_attributes` from `User` model

- [ ] Remove or change seeded user in `db/seeds.rb` if previously using `Authlogic`

- [ ] Remove UserSession routes:

```
get 'login' => 'user_sessions#new', as: :login
get 'logout' => 'user_sessions#destroy', as: :logout
get 'validate' => 'user_sessions#validate', as: :validate

resources :user_sessions
```

## Add Devise and OmniAuth

- [ ] Add to Gemfile (check for the most recent tag and devise version at the time of your install):

```
gem 'omniauth-nyulibraries', github: 'NYULibraries/omniauth-nyulibraries',  tag: 'v2.0.0'
gem 'devise', '~> 3.4.1'
```

- [ ] Create `config/initializers/devise.rb` as follows:

```
Devise.setup do |config|
  config.mailer_sender = 'lib-no-reply@nyu.edu'
  require 'devise/orm/active_record'
  config.secret_key = ENV['SECRET_TOKEN']
  config.strip_whitespace_keys = [ :email ]
  config.skip_session_storage = [:http_auth]
  config.stretches = Rails.env.test? ? 1 : 10
  config.reconfirmable = true
  config.password_length = 8..128
  config.reset_password_within = 60.minutes
  config.sign_out_via = :get
  config.omniauth :nyulibraries, ENV['APP_ID'], ENV['APP_SECRET']
end
```

- [ ] Add Devise columns to `User` table: `rails g migration AddDeviseToUsers`

```
class AddDeviseToUsers < ActiveRecord::Migration
  def self.up
    change_table(:users) do |t|
      ## Trackable
      t.integer  :sign_in_count, :default => 0, :null => false
      t.datetime :current_sign_in_at
      t.datetime :last_sign_in_at
      t.string   :current_sign_in_ip
      t.string   :last_sign_in_ip
    end
  end

  def self.down
    remove_column :users, :sign_in_count
    remove_column :users, :current_sign_in_at
    remove_column :users, :last_sign_in_at
    remove_column :users, :current_sign_in_ip
    remove_column :users, :last_sign_in_ip
  end
end
```

- [ ] Add new user fields to `User` table: `rails g migration AddLoginFieldsToUsers`

```
class AddLoginFieldsToUsers < ActiveRecord::Migration
  def up
    add_column :users, :provider, :string, null: false, default: ""
    add_column :users, :aleph_id, :string
    add_column :users, :institution_code, :string
    add_column :users, :patron_status, :string
  end

  def down
    remove_column :users, :provider
    remove_column :users, :aleph_id
    remove_column :users, :institution_code
    remove_column :users, :patron_status
  end
end
```

- [ ] Add index to `User` table: `rails g migration AddUsernameProviderIndexToUsers`

```
class AddUsernameProviderIndexToUsers < ActiveRecord::Migration
  def up
    add_index :users, [:username, :provider], unique: true
  end

  def down
    remove_index :users, [:username, :provider]
  end
end
```

- [ ] Populate new user fields from `user_attributes`: `rails g migration PopulateUserFieldsFromUserAttributes` (add some catch all `rescue ''` statements since we don't care if there are existing data errors, this data population is just a convenience for speed, these fields will be populated when user logs in for the first time)

```
class PopulateUserFieldsFromUserAttributes < ActiveRecord::Migration
  def up
    say_with_time "Migrating User Attributes" do
      User.class_eval { serialize :user_attributes }
      User.all.each do |user|
        unless user.user_attributes.blank?
          user.update_attribute :aleph_id, user.user_attributes[:nyuidn] rescue ''
          user.update_attribute :patron_status, user.user_attributes[:bor_status] rescue ''
          user.update_attribute :institution_code, user.user_attributes[:primary_institution] rescue ''
        end
      end
    end
  end

  def down
  end
end
```

- [ ] Add Devise to the `User` model:

```
devise :omniauthable, omniauth_providers: [:nyulibraries]
```

- [ ] Add the Devise routes:

```
devise_for :users, controllers: { omniauth_callbacks: 'users/omniauth_callbacks' }
devise_scope :user do
  get 'logout', to: 'devise/sessions#destroy', as: :logout
  get 'login', to: redirect { |params, request| "#{Rails.application.config.relative_url_root}/users/auth/nyulibraries?#{request.query_string}" }, as: :login
end
```

- [ ] Along with specs to `spec/routing/user_routing_spec.rb`:

```
require 'rails_helper'
describe 'routes for users' do
  describe 'GET /users/auth/nyulibraries' do
    subject { get('/users/auth/nyulibraries') }
    it do
      should route_to({
        controller: 'users/omniauth_callbacks',
        action: 'passthru',
        provider: 'nyulibraries'
      })
    end
  end

  describe 'POST /users/auth/nyulibraries' do
    subject { post('/users/auth/nyulibraries') }
    it do
      should route_to({
        controller: 'users/omniauth_callbacks',
        action: 'passthru',
        provider: 'nyulibraries'
      })
    end
  end

  describe 'GET /users/auth/nyulibraries/callback' do
    subject { get('/users/auth/nyulibraries/callback') }
    it { should route_to({controller: 'users/omniauth_callbacks', action: 'nyulibraries'}) }
  end

  describe 'POST /users/auth/nyulibraries/callback' do
    subject { post('/users/auth/nyulibraries/callback') }
    it { should route_to({controller: 'users/omniauth_callbacks', action: 'nyulibraries'}) }
  end
end
```

- [ ] Create the OmniauthCallbacksController in `app/controllers/users/omniauth_callbacks_controller.rb`:

```
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  before_filter :require_valid_omniauth, only: :nyulibraries
  def nyulibraries
    # Find existing or initialize new user,
    # and save new attributes each time
    @user = find_user_with_or_without_provider.first_or_initialize(attributes_from_omniauth)
    @user.update_attributes(attributes_from_omniauth)

    if @user.persisted?
      sign_in_and_redirect @user, event: :authentication
      logger.info(find_message(:success, kind: "NYU Libraries"))
    else
      session["devise.nyulibraries_data"] = request.env["omniauth.auth"]
      redirect_to root_path
    end
  end

  def find_user_with_or_without_provider
    @find_user_with_or_without_provider ||= (find_user_with_provider.present?) ? find_user_with_provider : find_user_without_provider
  end

  def find_user_with_provider
    @find_user_with_provider ||= User.where(username: omniauth.uid, provider: omniauth.provider)
  end

  def find_user_without_provider
    @find_user_without_provider ||= User.where(username: omniauth.uid, provider: "")
  end

  def require_valid_omniauth
    head :bad_request unless valid_omniauth?
  end

  def valid_omniauth?
    omniauth.present? && omniauth.provider.to_s == 'nyulibraries'
  end

  def omniauth
    @omniauth ||= request.env["omniauth.auth"]
  end

  def omniauth_provider
    @omniauth_provider ||= omniauth.provider
  end

  def attributes_from_omniauth
    {
      provider: omniauth_provider,
      email: omniauth_email,
      firstname: omniauth_firstname,
      lastname: omniauth_lastname,
      institution_code: omniauth_institution,
      aleph_id: omniauth_aleph_id,
      patron_status: omniauth_patron_status
    }
  end

  def omniauth_email
    @omniauth_email ||= omniauth.info.email
  end

  def omniauth_firstname
    @omniauth_firstname ||= omniauth.info.first_name
  end

  def omniauth_lastname
    @omniauth_lastname ||= omniauth.info.last_name
  end

  def omniauth_institution
    @omniauth_institution ||= omniauth.extra.institution_code
  end

  def omniauth_identities
    @omniauth_identities ||= omniauth.extra.identities
  end

  def omniauth_aleph_identity
    @omniauth_aleph_identity ||= omniauth_identities.find do |omniauth_identity|
      omniauth_identity.provider == 'aleph'
    end
  end

  def omniauth_aleph_id
    unless omniauth_aleph_identity.blank?
      @omniauth_aleph_id ||= omniauth_aleph_identity.uid
    end
  end

  def omniauth_patron_status
    unless omniauth_aleph_identity.blank?
      @omniauth_patron_status ||= omniauth_aleph_identity.properties.patron_status
    end
  end
end

```

- [ ] Add `new_session_path` function to `ApplicationController`:

```
# Alias new_session_path as login_path for default devise config
def new_session_path(scope)
  login_path
end
```

- [ ] Add `after_sign_in_path_for` to `ApplicationController` to redirect to the last active location in the client application:

```
def after_sign_in_path_for(resource)
  request.env['omniauth.origin'] || stored_location_for(resource) || root_path
end
```

- [ ] You may have to add the following line to your `ApplicationController` if you were previously using the Authpds InstitutionHelper (assuming using `gem 'nyulibraries-assets', '~> 4.4.0'`):

```
include Nyulibraries::Assets::InstitutionsHelper
```

## Add Single Sign Out

- [ ] Add `after_sign_out_path_for` to `ApplicationController`:

```
# After signing out from the local application,
# redirect to the logout path for the Login app
def after_sign_out_path_for(resource_or_scope)
  if logout_path.present?
    logout_path
  else
    super(resource_or_scope)
  end
end

def logout_path
  if ENV['LOGIN_URL'].present? && ENV['SSO_LOGOUT_PATH'].present?
    "#{ENV['LOGIN_URL']}#{ENV['SSO_LOGOUT_PATH']}"
  end
end
private :logout_path
```

This assumes you've set `SSO_LOGOUT_PATH` and that you have a universal `LOGIN_URL` set so that at potential logout url would be `https://login.library.nyu.edu/logout`

- [ ] Change session cookie domain to `.library.nyu.edu` in `config/initializers/session_store.rb`:

```
Rails.application.config.session_store :cookie_store, key: '_APP_NAME_session', domain: '.library.nyu.edu' unless Rails.env.test?
```

Or if you have the environment variable `COOKIE_DOMAIN` set:

```
Rails.application.config.session_store :cookie_store, key: '_APP_NAME_session', domain: ENV['LOGIN_COOKIE_DOMAIN'] unless Rails.env.test?
```

Adding the `unless Rails.env.test?` stops cucumber from freaking out about cross-site forgery when trying to create cookies from `.library.nyu.edu` being accessed from localhost.

## Add Passive Login

[See Instructions](https://github.com/NYULibraries/login/blob/development/CONTRACT.md#passive-login)

## Retiring Authlogic User Fields

Once we are sure that the changes work with the new codebase we are free to delete the old retired authlogic user fields:

- [ ] `rails g migration RemoveAuthlogicFieldsFromUsers`:

```
class RemoveAuthpdsFieldsFromUsers < ActiveRecord::Migration
  def up
    remove_column :users, :mobile_phone if column_exists? :users, :mobile_phone
    remove_column :users, :crypted_password if column_exists? :users, :crypted_password
    remove_column :users, :password_salt if column_exists? :users, :password_salt
    remove_column :users, :session_id if column_exists? :users, :session_id
    remove_column :users, :persistence_token if column_exists? :users, :persistence_token
    remove_column :users, :login_count if column_exists? :users, :login_count
    remove_column :users, :last_request_at if column_exists? :users, :last_request_at
    remove_column :users, :current_login_at if column_exists? :users, :current_login_at
    remove_column :users, :last_login_at if column_exists? :users, :last_login_at
    remove_column :users, :last_login_ip if column_exists? :users, :last_login_ip
    remove_column :users, :current_login_ip if column_exists? :users, :current_login_ip
  end

  def down
    add_column :users, :mobile_phone, :string unless column_exists? :users, :mobile_phone, :string
    add_column :users, :crypted_password, :string unless column_exists? :users, :crypted_password, :string
    add_column :users, :password_salt, :string unless column_exists? :users, :password_salt, :string
    add_column :users, :session_id, :string unless column_exists? :users, :session_id, :string
    add_column :users, :persistence_token, :string unless column_exists? :users, :persistence_token, :string
    add_column :users, :login_count, :integer unless column_exists? :users, :login_count, :integer
    add_column :users, :last_request_at, :string unless column_exists? :users, :last_request_at, :string
    add_column :users, :current_login_at, :string unless column_exists? :users, :current_login_at, :string
    add_column :users, :last_login_at, :string unless column_exists? :users, :last_login_at, :string
    add_column :users, :last_login_ip, :string unless column_exists? :users, :last_login_ip, :string
    add_column :users, :current_login_ip, :string unless column_exists? :users, :current_login_ip, :string
  end
end
```

- [ ] Remove `user_attributes` from `User` table: `rails g migration RemoveUserAttributesFromUsers`

```
class RemoveUserAttributesFromUsers < ActiveRecord::Migration
  def up
    remove_column :users, :user_attributes
  end

  def down
    add_column :users, :user_attributes, :text
  end
end
```

## Changes in testing from Authlogic to OmniAuth

### General

- References to the AuthLogic function `save_without_session_maintenance` will fail once you've removed authlogic.

### TestCase

#### In `test_helper.rb`

Remove any references to Authlogic:

```
require 'authlogic'
require 'authlogic/test_case'
```

#### In tests

Where you may have had

```
setup do
  activate_authlogic
  # Pretend we've already checked PDS/Shibboleth for the session
  @controller.session[:attempted_sso] = true
end
```

Replace with

```
include Devise::TestHelpers

setup do
  @request.env["devise.mapping"] = Devise.mappings[:user]
end
```

And change any lines reading

```
UserSession.create(user)
```

to

```
sign_in user
```

### FactoryGirl

If your old application was using FactoryGirl for factories then you may have lines in the UserFactory that look like the following, remove them:

```
password_salt { Authlogic::Random.hex_token }
crypted_password { Authlogic::CryptoProviders::Sha512.encrypt("#{username}#{password_salt}") }
persistence_token { Authlogic::Random.hex_token }
```

### VCR

If your cassettes are not carefully curated for your app then you could easily just re-record them all.

If they are not however you will need to remove the request to PDS in each of them. Remove the full request:

```
- request:
    method: post
    uri: https://login.library.edu/pds
...
  recorded_at: Thu, 04 Sep 2014 15:16:07 GMT
```

### RSpec
