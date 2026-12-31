source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby file: '.ruby-version'

# Metadata presenter - if you need to be on development you can uncomment
# one of these lines:
# gem 'metadata_presenter',
#   github: 'ministryofjustice/fb-metadata-presenter',
#   branch: 'CDPTKAN-1342-govuk-frontend-to-latest-6.X'
# gem 'metadata_presenter', path: '../fb-metadata-presenter'
gem 'metadata_presenter', '3.4.32'

gem 'aws-sdk-s3'
gem 'bootsnap', '>= 1.4.2', require: false
gem 'faraday'
gem 'faraday_middleware'
gem 'fb-jwt-auth', '0.10.0'
gem 'json', '< 3'
gem 'jwt'
gem 'ostruct'
gem 'prometheus-client', '~> 4.2.0'
gem 'puma', '~> 8.1', '>= 8.1.5'
gem 'rack', '~> 3.2.9'
gem 'rails', '~> 8.1.4.1'
gem 'sass-rails', '>= 6'
gem 'sentry-rails', '~> 7.3'
gem 'sentry-ruby', '~> 7.1'
gem 'shakapacker', '~> 10.3'

group :development, :test do
  gem 'brakeman'
  gem 'byebug'
  gem 'capybara'
  gem 'dotenv-rails', '~> 3.2.0'
  gem 'rails-controller-testing'
  gem 'rspec-rails', '~> 8.1.0'
  gem 'simplecov'
  gem 'simplecov-console'
  gem 'site_prism', '~> 6.0'
  gem 'timecop'
  gem 'webmock'
end

group :development do
  gem 'listen', '~> 3.10'
  gem 'rubocop', '~> 1.59'
  gem 'rubocop-govuk', '~> 6.0.0'
  gem 'spring', '~> 4.7.0'
  gem 'spring-watcher-listen', '~> 2.1.0'
  gem 'web-console', '>= 3.3.0'
end
