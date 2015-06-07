## delay

Delay is the number of seconds to pause the fetcher for a queue when it's empty.

Given this configuration:

```yaml
delay: 25,
queues:
  - [queue1, 1]
  - [queue2, 2]
```

If Shoryuken tries to fetch messages from `queue1` and it has no messages, Shoryuken will pause the fetcher for `queue1` for 25 seconds, `queue2` will not be affected.

Usually having a delay is more cost efficient, but if you want to consume messages as soon as they get in the queue, I would recommend to set `delay: 0` to stop pausing a fetcher for a queue when it's empty. First 1 million Amazon SQS Requests per month are free (see [SQS pricing](https://aws.amazon.com/sqs/pricing/)), so even with a host checking for new messages every second you will stay in the free tier.

## queues

A single Shoryuken process can consume messages from multiple queues. You can define your queues and their respective priorities as follows:

```yaml
queues:
  - [queue1, 1]
  - [queue2, 2]
```

The priority above causes Shoryuken to process `queue2` twice more than `queue1`.

Have a look at [Worker Options/queue](https://github.com/phstc/shoryuken/wiki/Worker-options#queue) to associate a worker with a queue.