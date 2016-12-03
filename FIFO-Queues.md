If you have a queue configured as a [FIFO Queue](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html), Shoryuken will auto detect it, and treat all messages sent to that queue as FIFO messages.

## How does that work

If you send a message using [`perform_async`](https://github.com/phstc/shoryuken/wiki/Sending-a-message) or [ActiveJob](https://github.com/phstc/shoryuken/wiki/Rails-Integration-Active-Job), Shoryuken will automatically set the Message Group ID to `ShoryukenMessage` and the Message Deduplication ID to a SHA-256 hash based on the message body.

If you want to set specific values to Message Group ID and Message Deduplication ID, 
you can use `send_message` to set them:

```ruby
Shoryuken::Client.queues('default').send_message(message_body: 'body', message_group_id: 'id', message_deduplication_id: 'id')
```

## Receiving messages

There's no special configuration needed to receive FIFO messages, you only need to configure the queue in the [same way you would if it was a standard queue](https://github.com/phstc/shoryuken/wiki/Shoryuken-options#queues).