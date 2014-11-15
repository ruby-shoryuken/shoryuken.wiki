There are a couple ways to send a message using Shoryuken.

Using `perform_async`: 

```ruby
MyWorker.perform_async('Pablo')
``` 

it also accepts a Hash as a parameter, which is automatically converted into JSON:

```ruby
MyWorker.perform_async(field: 'test', other_field: 'other')
```

Or using the [aws-sdk](https://github.com/aws/aws-sdk-ruby): 

```ruby
Shoryuken::Client.queues('default').send_message('Pablo')
```

The `Shoryuken::Client.queues` returns a cached [AWS::SQS::Queue](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/Queue.html) for the given queue.

## Multiple workers for the same queue

If you have multiple workers defined for the same queue **you must use** `perform_async`, because it sets a message header `shoryuken_class` which is used to determine the worker consume the message.

## Delaying a message

You can delay a message up to 15 minutes using the AWS SDK `send_message` method.

```ruby
# http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/Queue.html#send_message-instance_method
# @option options [Integer] :delay_seconds The number of seconds to
#   delay the message. The message will become available for
#   processing after the delay time has passed.
#   If you don't specify a value, the default value for the
#   queue applies.  Should be from 0 to 900 (15 mins).

MyWorker.perform_in(60, 'Pablo') # 60 seconds
MyWorker.perform_at(Time.now, 'Pablo')

# or using the [AWS::SQS::Queue](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/Queue.html) directly
Shoryuken::Client.queues('hello').send_message('Pablo', delay_seconds: 60)
```