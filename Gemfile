# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

group :development, :test do
  # html-to-markdown 3.20 and later require Ruby 3.3, and 3.19 fails to build its native extension on Ruby 3.2.
  gem 'html-to-markdown' if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new('3.3')
  gem 'rake'
  gem 'rspec'
  gem 'rubocop'
  gem 'rubocop-rake'
  gem 'rubocop-rspec'
  gem 'simplecov'
  gem 'simplecov-lcov', require: false
end
