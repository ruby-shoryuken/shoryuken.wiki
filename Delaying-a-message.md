## delay_seconds

You can delay a message up to 15 minutes using the AWS SDK `send_message` method.

```ruby
# http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/Queue.html#send_message-instance_method
# @option options [Integer] :delay_seconds The number of seconds to
#   delay the message. The message will become available for
#   processing after the delay time has passed.
#   If you don't specify a value, the default value for the
#   queue applies.  Should be from 0 to 900 (15 mins).

HelloWorker.perform_in(60, 'Pablo') # 60 seconds
HelloWorker.perform_at(Time.now, 'Pablo')

# or using the [AWS::SQS::Queue](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/Queue.html) directly
Shoryuken::Client.queues('hello').send_message('Pablo', delay_seconds: 60)
```
