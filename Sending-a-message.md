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

[Check the Delaying a message documention](https://github.com/phstc/shoryuken/wiki/Delaying-a-message)