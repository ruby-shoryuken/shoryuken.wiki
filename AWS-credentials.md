The AWS credentials set in the `shoryuken.yml` are only read by the `shoryuken` process. To enqueue messages from other processes, set the credentials, Shoryuken won't set them.

## Setting AWS credentials

### ENV variables

```
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=...
```

### Rails initializer

```ruby
# config/initializers/aws_sdk.rb
Aws.config = {
  credentials: Aws::Credentials.new('AWS_ACCESS_KEY_ID', 'AWS_SECRET_ACCESS_KEY'),
  region: 'us-east-1',
}
```

### IAM roles

If you are using IAM roles, you don't need to the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, but you need to set `AWS_REGION`.