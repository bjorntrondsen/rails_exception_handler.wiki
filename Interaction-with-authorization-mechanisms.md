The error responses are rendered through the standard Rails stack, so if you're using an authentication mechanism like declarative_authorization and have it set up to block everything by default, then you will need to grant access two actions in the error_response_controller. They are called :index and :dummy_action.

For declarative_authorization this line to **config/initializers/rails_exception_handler.rb**:
```ruby
ErrorResponseController.send(:filter_access_to, :all)
```
And then an authorization rule:

```ruby
role :guest do
  has_permission_on(:error_response, :to => [:index, :dummy_action])
end
```