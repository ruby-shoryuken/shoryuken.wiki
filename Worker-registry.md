For retrieving which worker to call for each queue/message, Shoryuken uses [`DefaultWorkerRegistry`](https://github.com/ruby-shoryuken/shoryuken/blob/main/lib/shoryuken/default_worker_registry.rb), this is the default behavior, but if you have a special need, you can set a custom one.

```ruby
class CustomWorkerRegistry
  def fetch_worker(queue, message)
    ...
    worker_class = begin
                     Shoryuken::Helpers::StringUtils.constantize(worker_class_name)
                   rescue NameError
                     [your Worker here]
                   end
    ...
  end
end
```

> **Note:** Prior to Shoryuken 7.0, `String#constantize` was available as a core extension.
> In 7.0+, core class monkey-patching was removed. Use `Shoryuken::Helpers::StringUtils.constantize` instead.

...and register it in your initializer
```ruby
# config/initializers/shoryuken.rb
Shoryuken.worker_registry = CustomWorkerRegistry.new
```
