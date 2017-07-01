## Plain ruby

### Create a worker

```ruby
class HelloWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'hello', auto_delete: true

  def perform(sqs_msg, name)
    puts "Hello, #{name}"
  end
end
```

### Create a queue

```shell
bundle exec shoryuken sqs create hello
```

### Start Shoryuken

```shell
bundle exec shoryuken -q my-queue -r ./hello_worker.rb
```

### Enqueue a message

```ruby
HelloWorker.perform_async('Ken')
```
