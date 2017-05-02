Shoryuken fires process lifecycle events when starting up and shutting down:

```ruby
Shoryuken.configure_server do |config|
  config.on(:startup) do
    make_some_singleton
  end

  config.on(:quiet) do
    keep_on_keeping_on
  end

  config.on(:dispatch) do
    dispatching_jobs_to_available_workers
  end

  config.on(:shutdown) do
    stop_the_world
  end
end
```

This can be particularly useful for running additional Celluloid actors along with the Shoryuken processor.