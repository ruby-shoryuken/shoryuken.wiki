Shoryuken has a built-in client for [AWS SNS](https://aws.amazon.com/sns/).

You can access the client via `Shoryuken::Client.sns`, which returns an instance of [Aws::SNS::Client](https://docs.aws.amazon.com/sdkforruby/api/Aws/SNS/Client.html).

## Publishing a message

```ruby
Shoryuken::Client.sns.publish(target_arn: 'arn:aws:sns:us-east-1:...', message: 'Hi there')
```

More options on [publish](https://docs.aws.amazon.com/sdkforruby/api/Aws/SNS/Client.html#publish-instance_method).

## SNS Fanout

[Fanout a message across multiple queues](http://www.pablocantero.com/blog/2014/11/29/sqs-to-the-rescue/#sns-to-sqs).