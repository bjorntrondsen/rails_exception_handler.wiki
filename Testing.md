Because modifying the middleware stack at runtime is hard, you can keep the exception handler enabled during boot by enabling it for the test environment in the initializer, and then toggling it on/off from Rspec on a test by test basis.

config/initializers/rails_exception_handler.rb
```ruby
RailsExceptionHandler.configure do |config|
  config.environments = %i(production test)
  # ...
end
```
spec/ rails_helper.rb
```ruby
RSpec.configure do |config|
  config.before(:each) do |example|
    RailsExceptionHandler.configure do |config|
      config.environments = example.metadata[:enable_rails_exception_handler] ? [:test] : []
      config.storage_strategies = [:rails_log]
      # anything else that needs overriding from initializers/rails_exception_handler.rb
    end
  end
end
```
spec/request/exception_tracking_spec.rb
```ruby
require 'rails_helper'
describe 'exception tracking', :enable_rails_exception_handler do
  it "should" do
    # ...
  end
end
```