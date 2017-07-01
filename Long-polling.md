By default Shoryuken does not use [`long polling`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-long-polling.html), for turning it on, you need to configure it as follows:


```ruby
# config/initializers/shoryuken.rb
Shoryuken.sqs_client_receive_message_opts = { wait_time_seconds: 20 } # must be between 0 and 20 seconds
```