Shoryuken has built in two polling strategies `WeightedRoundRobin` and `StrictPriority`, but you are free to extend it and use your own polling strategy in case you have a special need.

## WeightedRoundRobin

`WeightedRoundRobin` is the default polling strategy, it works as follows: 

Given the configuration below:

```yaml
queues:
  - [queue1, 8]
  - [queue2, 4]
  - [queue3, 1]
```

A queue weight starts at 1, and after every fetch returning messages, it gets increased one-by-one until it reaches the max weight.

Supposing all queues are full of messages, how it would look like:

1. fetches messages from `queue1`
2. fetches messages from `queue2`
3. fetches messages from `queue3`
4. fetches messages from `queue1`
5. fetches messages from `queue1`
6. fetches messages from `queue2`
7. fetches messages from `queue2`
8. fetches messages from `queue3`

If `delay` is configured:

```yaml
delay: 10
queues:
  - [queue1, 8]
  - [queue2, 4]
  - [queue3, 1]
```

When a queue gets empty, the queue will be paused for the number of seconds specified in `delay`. 

## StrictPriority

`StrictPriority` will cause Shoryuken to keep fetching messages from the highest priority queue until it returns no messages, it will then try the next highest priority queue, etc.

```yaml
queues:
  - [queue1, 3]
  - [queue2, 2]
  - [queue3, 1]
```

While `queue1` has messages, Shoryuken won't try to fetch message from `queue2` or `queue1`.

`delay` is also supported for `StrictPriority`. With `delay` being 0, every iteration will cause Shoryuken to try the queues in priority order, stopping once it finds a job.

For switching to `StrictPriority`:

```ruby
Shoryuken.configure_server do |config|
  config.options[:polling_strategy] = Polling::StrictPriority
end
```