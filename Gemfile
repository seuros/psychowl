# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

gem 'minitest', '~> 6.0'
gem 'padded_cell', '~> 0.6' if RUBY_ENGINE == 'ruby' && !Gem.win_platform?
gem 'rake', '~> 13.4'
gem 'rake-compiler', '~> 1.3'
gem 'yard', '~> 0.9'

# Optional integrations, exercised by the test suite
gem 'activemodel', '>= 8.1'

# Builds the native extension (rake compile, rake gem:native)
gem 'rb_sys', '~> 0.9.130'
