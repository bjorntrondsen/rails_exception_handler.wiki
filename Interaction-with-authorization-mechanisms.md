The error responses are rendered through the standard Rails stack, so if you're using an authorization mechanism like declarative_authorization, and have it set up to block everything by default, then you will need to grant access to actions in the error_response_controller. They are called :index and :dummy_action.

For declarative_authorization you can add a line to the after_initialize callback in **config/rails_exception_handler.rb**:

```ruby
config.after_initialize do
  ErrorResponseController.send(:filter_access_to, :all)
end
```
And then an authorization rule:

```ruby
role :guest do
  has_permission_on(:error_response, :to => [:index, :dummy_action])
end
```

If you are using a different authorization mechanism, like CanCan, I'd appreciate if you'd update this entry with instructions on how to properly configure it for the exception handler.