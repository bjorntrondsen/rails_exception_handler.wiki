This page is work in progress. Feel free to extend it.

```ruby
config.store_request_info do |storage,request|
  storage[:target_url] =    request.url
  storage[:referer_url] =   request.referer
  storage[:params] =        request.params.inspect
  storage[:user_agent] =    request.user_agent
end

config.store_exception_info do |storage,exeception|
  storage[:class_name] =   exception.class.to_s
  storage[:message] =      exception.to_s
  storage[:trace] =        exception.backtrace.join("\n")
end

config.store_environment_info do |storage,env|
  storage[:doc_root] =      env['DOCUMENT_ROOT']
  storage[:rack_errors] =   env['rack.errors']
  storage[:ac_path_params]  env['action_controller.request.path_parameters']
end

config.store_global_info do |storage|
  storage[:app_name] =     Rails.application.class.parent_name
  storage[:created_at] =   Time.now
end
```