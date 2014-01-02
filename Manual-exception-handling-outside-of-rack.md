You might want to catch exceptions that happens outside of Rack, for instance if you have cron tasks running. These errors will not be caught automatically as no request are fired through the Rack stack. It is definitely a workaround, but you can catch the error manually and send it to the exception handler for processing.

Let's say you have a created a web shop and you have scheduler that runs once a week to clear out orders that was abandoned before they were confirmed. The scheduler simply calls Order.clear_abandoned. If something goes wrong there, you will not be notified unless you write some code to catch the exception manually.

Here's what the code would look like

```ruby
class Order < ActiveRecord::Base
  def self.clear_abandoned
    begin
      # Do your thing
    rescue Exception => exception
      if(RailsExceptionHandler.configuration.activate?)
        exception_handler = RailsExceptionHandler::Handler.new({'REQUEST_METHOD' => "GET", "rack.input" => ""}, exception)
        exception_handler.handle_exception
      else
        raise exception
      end
    end
  end
end
```