## shoryuken_options(...)

### queue

The `queue` option associates a queue with a worker.

```ruby
class MyWorker
  include Shoryuken::Worker
  
  shoryuken_options queue: 'my_queue'
  
  def perform(sqs_msg, body); end
end
```


You can also pass a block to define the queue:

```ruby
class MyWorker
  include Shoryuken::Worker
  
  shoryuken_options queue: ->{ "#{ENV['APPLICATION_ENV']}_my_queue" }

  # shoryuken_options queue: ->{ "#{Socket.gethostname}_my_queue" }
    
  def perform(sqs_msg, body); end
end
```

If you define multiple workers for the same queue and send messages without using `perform_async` Shoryuken will use the latest loaded worker to consume the message, check: [Multiple workers for the same queue](https://github.com/phstc/shoryuken/wiki/Sending-a-message#multiple-workers-for-the-same-queue) for more details.

### auto_delete

When `auto_delete` is `true`, Shoryuken deletes the messages after their consumption, but only in case the worker doesn't raise any exception during the consumption. Default `false`.

As `auto_delete` is `false` by default, remember to set it to `true` or call `sqs_msg.delete` before ending the `perform` method, otherwise the messages will get back to the queue, becoming available to be consumed again.

### batch

When `batch` is `true` Shoryuken sends the messages in batches to the workers instead of individually. Default `false`.

One of the advantages of `batch` is when you use APIs that accept batch, for example [Keen IO](http://keen.io).

The `BatchableKeenIOWorker` example below is more efficient than the `KeenIOWorker`. This better efficiency isn't a general rule, it depends on the use case.

```ruby
class KeenIOWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'keen_io', auto_delete: true, body_parser: :json

  def perform(sqs_msg, event)    
    Keen.publish 'stats', event
  end
end

class BatchableKeenIOWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'keen_io', auto_delete: true, batch: true, body_parser: :json

  def perform(sqs_msgs, events)
    Keen.publish_batch 'stats' => events
  end
end
```

### body_parser

The `body_parser` allows to parse the body before calling the `perform` method. It accepts symbols: `:json` or `:text` or a block returning the body or a class that responds to `.parse`. Default `:text`.

```ruby
class MyWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'default', body_parser: :json
  # shoryuken_options queue: 'default', body_parser: ->(sqs_msg){ REXML::Document.new(sqs_msg.body) }
  # shoryuken_options queue: 'default', body_parser: JSON


  def perform(sqs_msg, hash)
    puts hash['name']

    sqs_msg.delete
  end
end
```