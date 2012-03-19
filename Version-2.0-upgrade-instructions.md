Version 2 supports an API for configuring what information you wish to store about the exception that occurred. To make version 2 backwards compatible with version 1 you need to add the following configuration to 
**config/initializers/rails_exception_handler.rb**:

```ruby
config.store_request_info do |storage,request|
  storage[:target_url] =  request.url
  storage[:referer_url] = request.referer
  storage[:params] =      request.params.inspect
  storage[:user_agent] =  request.user_agent
end
config.store_exception_info do |storage,exception|
  storage[:class_name] =   exception.class.to_s
  storage[:message] =      exception.to_s
  storage[:trace] =        exception.backtrace.join("\n")
end
config.store_environment_info do |storage,env|
  # Not in use in v1.0, leave it out if you want
end
config.store_global_info do |storage|
  storage[:app_name] =     Rails.application.class.parent_name
  storage[:created_at] =   Time.now
end
```