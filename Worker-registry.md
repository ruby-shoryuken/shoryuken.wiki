For retrieving which worker to call for each queue/message, Shoryuken uses [`DefaultWorkerRegistry`](https://github.com/phstc/shoryuken/blob/master/lib/shoryuken/default_worker_registry.rb), this is the default, behavior, but if you have a special need, you can set a custom one.

```ruby
# config/initializers/shoryuken.rb
Shoryuken.worker_registry = CustomWorkerRegistry.new
```