# frozen_string_literal: true

source "https://rubygems.org"

gemspec

group :development, :test do
  gem "debug_me"
  gem "flay"
  gem "flog"
  gem "minitest"
  gem "minitest-mock" # minitest 6 no longer bundles stub/Mock
  gem "minitest-reporters"
  gem "rake",     "~> 13.0"
  gem "reek"
  gem "rubocop"
  gem "ruby_llm", "~> 2.2.3" # 2.3.0's own claude_code provider does not work on macOS yet (crmne/ruby_llm#2115)
end

group :test do
  gem "simplecov", require: false
end
