There are a couple ways to send a message using Shoryuken.

### Using `perform_async`: 

```ruby
MyWorker.perform_async('Pablo')
``` 

it also accepts a Hash as a parameter, which is automatically converted into JSON:

```ruby
MyWorker.perform_async(field: 'test', other_field: 'other')
```

it's also possible to override where the job is queued to with an options hash:

```ruby
MyWorker.perform_async('Pablo')                     # will queue to the default queue
MyWorker.perform_async('Pablo', queue: 'important') # will queue to the 'important' queue
```

### Or using the queue object directly , which wraps [Aws::SQS::Client](https://docs.aws.amazon.com/sdkforruby/api/Aws/SQS/Client.html):

```ruby
# To send a single message
Shoryuken::Client.queues('default').send_message('msg 1')

# To send a single message as a Hash you need to put it in a hash with `message_body` as the key.
Shoryuken::Client.queues('default').send_message(message_body: { example: "data" })

# To send multiple messages
Shoryuken::Client.queues('default').send_messages(['msg 1', 'msg 2'])
```

## Delaying a message

You can delay a message up to 15 minutes.

```ruby
MyWorker.perform_in(60, 'Pablo') # 60 seconds
MyWorker.perform_at(Time.now, 'Pablo')
```

## AWS credentials

Check [AWS credentials](https://github.com/phstc/shoryuken/wiki/AWS-credentials) to make sure you have your aws-sdk before sending messages.