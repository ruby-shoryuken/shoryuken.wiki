Shoryuken doesn't provide any convenient method to create queues, so to create a queue you should use the [aws-sdk-ruby](https://github.com/aws/aws-sdk-ruby) as follows:

```ruby
sqs = AWS::SQS.new

sqs.queues.create('my_queue')
```
[QueueCollection#create documentation](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/SQS/QueueCollection.html#create-instance_method).

### Dead letter queue

[SQS Dead Letter Queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/SQSDeadLetterQueue.html) is a special queue to move messages that were retried more than a maximum defined number of attempts `maxReceiveCount`:

```ruby
sqs = AWS::SQS.new

dl_name = "my_queue_failures"
dl = sqs.queues.create(dl_name)

options = {}
options[:redrive_policy] = %Q{{"maxReceiveCount":"7", "deadLetterTargetArn":"#{dl.arn}"}"}

sqs.queues.create("my_queue", options)
```

In the example above if a message on "my_queue" returns to the queue more than 7 times, the message will be automatically moved to "my_queue_failures".

Check the [Retrying a message](https://github.com/phstc/shoryuken/wiki/Retrying-a-message) documentation, it can be a good companion for a dead letter queue.
