Shoryuken doesn't provide any convenient method to create queues, so to create a queue you should use the [aws-sdk-ruby](https://github.com/aws/aws-sdk-ruby) as follows:

```ruby
sqs = Aws::SQS::Client.new

sqs.create_queue({ queue_name: 'my_queue' })
```

Useful documentation: [Client#initialize](http://docs.aws.amazon.com/sdkforruby/api/Aws/SQS/Client.html#initialize-instance_method), [Client#create_queue](http://docs.aws.amazon.com/sdkforruby/api/Aws/SQS/Client.html#create_queue-instance_method)

### Dead letter queue

[SQS Dead Letter Queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/SQSDeadLetterQueue.html) is a special queue to move messages that were retried more than a maximum defined number of attempts `maxReceiveCount`:

```ruby
sqs = Aws::SQS::Client.new

dl = sqs.create_queue({queue_name: 'my_queue_failures'})
dl_arn = sqs.get_queue_attributes(queue_url: dl.queue_url, attribute_names: %w(QueueArn)).attributes['QueueArn']

attributes = {}
attributes['RedrivePolicy'] = %Q({"maxReceiveCount":"7", "deadLetterTargetArn":"#{dl_arn}"})

sqs.create_queue(queue_name: 'my_queue', attributes: attributes)
```

In the example above if a message on "my_queue" returns to the queue more than 7 times, the message will be automatically moved to "my_queue_failures".

Check the [Retrying a message](https://github.com/phstc/shoryuken/wiki/Retrying-a-message) documentation, it can be a good companion for a dead letter queue.

You can also create a Dead Letter Queue by configuring the queue from the AWS Console. First, create a queue that will be used for dead messages. Then, edit the other queue you would like to send dead messages to the dead-messages-queue by clicking on the queue, then "Queue Actions" and then "Configure Queue" from the Dropdown. From there, a modal should display with information on how to configure the dead-messages-queue to receive dead messages from the queue you're editing.