## Custom servers/containers

I recommend to run a Shoryuken process per CPU "core".

## Heroku

Add `worker` in your [Procfile](https://devcenter.heroku.com/articles/procfile):

```Procfile
worker: bundle exec shoryuken ...
```

Then:

```sh
heroku ps:scale worker=1
```

Shoryuken does not require a `web` process. You can disable `web` if you don't need it, or if you want to run Shoryuken in a separately Heroku app.

```sh
heroku ps:scale web=0
```

If you have only one dyno running `worker=1, web=0`, not matter if it's a `worker`, you will be on the [Heroku free tier](https://devcenter.heroku.com/articles/usage-and-billing#750-free-dyno-hours-per-app)!

## Capistrano

Use [capistrano-shoryuken](https://github.com/joekhoobyar/capistrano-shoryuken).

## OpsWorks

See [OpsWorks Recipe](https://github.com/carpet/opsworks-shoryuken).

## AWS Elastic Beanstalk

See [Example app for deploying Sinatra to AWS?](https://github.com/phstc/shoryuken/issues/48).

## systemd integration

See [systemd integration](https://github.com/phstc/shoryuken/issues/320#issuecomment-282290069).