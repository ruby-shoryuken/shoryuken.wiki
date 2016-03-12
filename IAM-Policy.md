Below is a minimum IAM Policy required for shoryuken to function.

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ShoryukenAccess",
      "Effect": "Allow",
      "Action": [
        "sqs:ChangeMessageVisibility",
        "sqs:ChangeMessageVisibilityBatch",
        "sqs:DeleteMessage",
        "sqs:DeleteMessageBatch",
        "sqs:GetQueueAttributes",
        "sqs:GetQueueUrl",
        "sqs:ReceiveMessage",
        "sqs:SendMessage",
        "sqs:SendMessageBatch",
      ],
      "Resource": [
        "QUEUE_ARN",
        "arn:aws:sqs:AWS_REGION:AWS_ACCOUNT_ID:QUEUE_NAME",
      ],
    }
  ],
}
```