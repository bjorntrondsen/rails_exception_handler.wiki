Because you cant modify the rack middleware stack on a test by test basis the easiest solution is to keep exepction handling enabled for the test environment and then modify the configuration to enable/disable

Load the exception handler middleware in test and production
```ruby
RailsExceptionHandler.configure do |config|
  config.environments = %i(production test)
  # ...
end
```

Disable the error handling for each spec by default
```ruby
RSpec.configure do |config|
  config.before(:each) do |example|
    allow(RailsExceptionHandler.configuration).to receive(:activate?).and_return(false)
  end
end
```

Enable exception handling in a spec
```ruby
describe 'exception tracking' do
  it 'should log exceptions' do
    allow(RailsExceptionHandler.configuration).to receive(:activate?).and_return(true)
    # ...
  end
end
```