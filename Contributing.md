So you want to contribute code to login? Awesome!
We encourage the following for getting enhancements/fixed incorporated into login.

1. Browse the source
2. Report bugs on GitHub Issues
3. Fork the repo and submit a pull request on GitHub, bonus points for increasing the testing coverage

## Testing
We love tests.
Please make sure you have tests to accompany your code changes.
A pull request with just a failing test is lovely.  
A pull request with just code changes and no tests is whatever the opposite of lovely is.
Tests are in [`spec`](/NYULibraries/login/tree/master/spec).
For testing Ruby and Rails code, we use [RSpec](https://www.relishapp.com/rspec/). Try to use [best practices](http://betterspecs.org/).
For deterministic HTTP testing we use [VCR](/vcr/vcr).

## Environments
Check out the various [environments](/NYULibraries/login/wiki/Environments) available.

## Jenkins
We use Jenkins and capistrano to deploy our code, so once your pull request has been merged, the changes will be pushed automatically to the appropriate environment.

## Components
There are many different parts to login, which means plenty of opportunities to contribute to improving the application. The main components are detailed below.

### UI
This being a rails application, UI components are in [`app/views`](/NYULibraries/login/tree/master/app/views) and [`app/assets`](/NYULibraries/login/tree/master/app/assets). At the NYU Division of Libraries we have [a shared set of layouts and assets](https://github.com/NYULibraries/login/blob/fec43c87afe1f96c08f7e1990f9965520c34c16f/Gemfile#L27-L32) that we leverage across applications so you may want to start there.

Keep in mind we use [Twitter's Bootstrap](https://getbootstrap.com/) front-end framework to, well, bootstrap our UI.

### Users
[Devise](/plataformatec/devise)

### Authentication
[OmniAuth](/intridea/omniauth)

### OAuth2 Provider
[Doorkeeper](/applicake/doorkeeper)
