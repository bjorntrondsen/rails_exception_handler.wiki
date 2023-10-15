Rspec example
```ruby
require 'rails_helper'

describe 'exception tracking' do
  before do
    # Enable the exception handler for these tests only
    allow(RailsExceptionHandler.configuration).to receive(:activate?).and_return(true)
    allow(RailsExceptionHandler.configuration).to receive(:storage_strategies).and_return([:rails_log])
    Rails.configuration.middleware = Rails.configuration.middleware.dup
    require Rails.root.join('config', 'initializers', 'rails_exception_handler.rb')
  end
end
```