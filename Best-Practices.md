## Design your workers to be idempotent

SQS provides [at-least-once message delivery](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html#standard-queues-at-least-once-delivery) by default, which means each job you published could end up being delivered more than once by SQS. That's why it is very important that you design your workers to be idempotent (they should be aware that the job might be worked on or already completed by another worker). Shoryuken can NOT handle this case because different workers don't share the knowledge across different jobs so there is no way to detect the job duplication at shoryuken's level. 

If retrying an idempotent job is expensive for your workflows, FIFO SQS queues may be used to reduce the likelihood of a duplicate job being worked.  FIFO SQS queues provide deduplication on writes inside a [five minute window when provided a valid message deduplication id](http://www.pablocantero.com/blog/2017/08/06/using-ruby-and-amazon-sqs-fifo-queues/), and on reads if the message is properly deleted before the visibility timeout expires.  This means that if no duplicate jobs are enqueued outside the five minute deduplication window, and no jobs fail to process and delete their associated messages, they will be executed exactly once.  Guaranteeing both of those conditions are met, however, is not something Shoryuken can support.

For more information please refer to [issue#257]( https://github.com/phstc/shoryuken/issues/257).

