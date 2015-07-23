## Deploy and Monitoring

##### Change database to Postgres replacing sqlite3 with pg

```bash
nano Gemfile
```

```ruby
# Use Postgres as the database for Active Record
gem 'pg'
```

```bash
bundle install
```

##### Update database config

```bash
nano config/database.yml
```

```yml
default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000
development:
  <<: *default
  database: rails_apz_dev
test:
  <<: *default
  database: rails_apz_test
production:
  <<: *default
  database: rails_apz_prod  
```

##### Setup database

```bash
rake db:create
rake db:migrate
```

##### Restart Rails server and open any page to check your app

```bash
rails s
```

```bash
open http://localhost:3000
```

##### Create Heroku App

```bash
heroku create
```

##### Get host name

```bash
export HOST_NAME_HEROKU=`heroku info -s | grep domain_name | cut -d= -f2`
```

##### Add host name to Recaptcha domains

```bash
open https://www.google.com/recaptcha/admin#list
```

##### Set ENV variables to Heroku

```bash
heroku config:set HOST_NAME=$HOST_NAME_HEROKU
heroku config:set SMTP_HOST=$SMTP_HOST
heroku config:set SMTP_PORT=$SMTP_PORT
heroku config:set SMTP_USER=$SMTP_USER
heroku config:set SMTP_PASS=$SMTP_PASS
heroku config:set RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY
heroku config:set RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY
```

##### Create database and redis

```bash
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
```

##### Install Unicorn as the app server and add rails_12factor

```bash
nano Gemfile
```

```ruby
# Use Unicorn as the app server
gem 'unicorn'
gem 'rails_12factor'
bundle install
```

##### Create Procfile for Unicorn and Sidekiq

```bash
nano Procfile
```

```bash
web: bundle exec unicorn -p $PORT -c ./config/unicorn.rb
worker: bundle exec sidekiq -q mailers -q default
```

##### Create Unicorn config

```bash
nano config/unicorn.rb
```

```ruby
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 90
preload_app true

before_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn master intercepting TERM and sending myself QUIT instead'
    Process.kill 'QUIT', Process.pid
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.connection.disconnect!
end

after_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn worker intercepting TERM and doing nothing. Wait for master to send QUIT'
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.establish_connection
end
```

##### Add Heroku to Git

```bash
git add .
git commit -m "Add Heroku config"
git push
```

##### Push to Heroku and migrate

```bash
git push heroku master
heroku run rake db:migrate
```

##### Start worker dyno

```bash
heroku ps:scale worker=1
```

##### Open the app

```bash
heroku open
```

##### Add Papertrail

```bash
heroku addons:create papertrail
heroku restart
```

```bash
heroku addons:open papertrail
```

##### Next step: [Update README](https://github.com/jp7internet/rails-apz/wiki/Update-README)
