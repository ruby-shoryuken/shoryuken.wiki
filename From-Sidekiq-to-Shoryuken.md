Although Shoryuken doesn't support the Sidekiq message format, the migration is straightforward. 

Shoryuken doesn't support the Sidekiq message format intentionally because:

* You can't basically move from Sidekiq to Shoryuken (as you could do from Resque to Sidekiq) and keep consuming old messages, because Shoryuken doesn't read messages from Redis, it "reads" from SQS. To migrate from Sidekiq to Shoryuken you will need to keep Sidekiq running until it consumes all pending jobs. The migration plan would be: start using Shoryuken, stop sending jobs to Sidekiq, but keep Sidekiq running until all enqueued jobs.

* Shoryuken tries to be as transparent as possible to SQS, so its message format is the same one supported by SQS a `string`. Anything you can save as a string (JSON, XML, strings, numbers etc) can be used with Shoryuken.

### Sidekiq

```ruby
class MyWorker
  include Sidekiq::Worker

  sidekiq_options queue: 'my_queue'

  def perform(arg)
    # ...
  end
end
```

### Shoryuken

```ruby
class MyWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'my_queue', auto_delete: true

  def perform(sqs_msg, arg)
    # ...
  end
end
```

## Configuration file

### sidekiq.yml

```yaml
:concurrency: 25
:pidfile: tmp/pids/sidekiq.pid
:queues:
  - default
  - [myqueue, 2]
```

### shoryuken.yml

```yaml
:concurrency: 25
:pidfile: tmp/pids/shoryuken.pid
:queues:
  - default
  - [myqueue, 2]
```

If you are not using [IAM roles for EC2](http://docs.aws.amazon.com/AWSSdkDocsRuby/latest/DeveloperGuide/ruby-dg-roles.html), you will need the ENV variables below exported. 

* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `AWS_DEFAULT_REGION` 

or the `aws` defined in shoryuken.yml.


```yaml
aws:
  access_key_id:      ...
  secret_access_key:  ...
  region:             ...

```

## Client usage

### Sidekiq

```ruby
MyWorker.perform_async('test')
```

### Shoryuken

```ruby
MyWorker.perform_async('test')
```

## Process

### Sidekiq

```sh
bundle exec sidekiq -r ./my_worker.rb -q my_queue
```

### Shoryuken

```sh
bundle exec shoryuken -r ./my_worker.rb -q my_queue
```