## Jobs Queue

##### Install Redis using Homebrew

```bash
brew install redis
```

##### Install Sidekiq

```bash
nano Gemfile
```

```ruby
gem 'sidekiq'
gem 'sinatra', require: nil
```

```bash
bundle install
```

##### Set Sidekiq as default queue_adapter

```bash
nano config/application.rb
```

```ruby
...
    config.active_job.queue_adapter = :sidekiq
  end
end
```

##### Set Sidekiq web interface

```bash
nano config/routes.rb
```

```ruby
...
require 'sidekiq/web'
mount Sidekiq::Web => '/sidekiq'
...
```

##### Ignore Redis dump.rdb for commits

```bash
echo dump.rdb >> .gitignore
```

##### Start Redis and Sidekiq for mailers

```bash
redis-server
```

```bash
sidekiq -q mailers
```

##### Restart Rails server

```bash
rails s
```

##### Open Rails console and send a message to queue (deliver_later)

```bash
rails c
```

```ruby
ArticleMailer.recommend(Article.first, 'jp@jp7.com.br').deliver_later
```

##### Open Sidekiq web interface and check if the job was processed

```bash
open http://localhost:3000/sidekiq
```

##### Add Sidekiq to Git

```bash
git add .
git commit -m "Add Sidekiq to send messages using queues"
```

##### Next step: [Email Controller and Views](https://github.com/jp7internet/rails-apz/wiki/Send-Email-Controller-and-Views)
