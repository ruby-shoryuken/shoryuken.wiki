## shoryuken_options(...)

```ruby
class MyWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'my_queue', delete: true, batch: false

  def perform(sqs_msg)
    # ...
  end
end
```

### queue

The `queue` attribute associates a queue with a worker, each queue can have only one associated worker. If you define two or more workers for the same queue, the latest loaded worker will be used as the queue worker. 

You can also pass a block to define the queue:

```ruby
shoryuken_options queue: ->{ "#{ENV['APPLICATION_ENV']}_my_queue" }

# shoryuken_options queue: ->{ "#{Socket.gethostname}_my_queue" }
```
It is useful to distinguish the queues in development, staging or production modes.

### delete

When `delete` is `true`, Shoryuken will delete the messages after their consumption, but only in case the worker doesn't raise any exception during the consumption. Default `false`.

### batch

Instead of sending messages individually to the workers, when `batch` is `true` Shoryuken sends the messages in batches to the workers. One of the advantages of doing that is when you use APIs that accept batch, for example [Keen IO](http://keen.io).

The `BatchableKeenIOWorker` example below is much more efficient than the `KeenIOWorker`

```ruby
class KeenIOWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'keen_io', delete: true, batch: false

  def perform(sqs_msg)
    event = JSON.parse(sqs_msg.body)
    
    Keen.publish 'stats', event
  end
end

class BatchableKeenIOWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'keen_io', delete: true, batch: true

  def perform(sqs_msg)
    events = sqs_msgs.map { |sqs_msg| JSON.parse(sqs_msg.body) }

    Keen.publish_batch 'stats' => events
  end
end
```