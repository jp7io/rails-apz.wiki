## Continuous Integration

##### Configure Travis

```bash
gem install travis
travis login --github-token YOUR_TOKEN
travis enable -r jp7internet/rails-apz
travis env set RECAPTCHA_PRIVATE_KEY $RECAPTCHA_PRIVATE_KEY -r jp7internet/rails-apz
travis env set RECAPTCHA_PUBLIC_KEY $RECAPTCHA_PUBLIC_KEY -r jp7internet/rails-apz
```

##### Add travis config

```bash
nano .travis.yml
```

```yml
language: ruby
cache: bundler
rvm:
  - 2.1.5
script:
  - bundle exec rake db:test:prepare
  - bundle exec rake test test
```

##### Add Travis config to Git

```bash
git add .
git commit -m "Add Travis"
git push
```

##### Wait a moment and check if travis is started

```bash
travis whatsup
```

##### Config gem for code coverage

```
echo "gem 'codeclimate-test-reporter', group: :test, require: nil" >> Gemfile
bundle install
```

##### Configure Code Climate

```bash
open https://codeclimate.com/github/signup
```

##### Add GitHub repository

![Add GitHub repository](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-add-github-repository.png)

##### Get code coverage key

![Get key for code coverage](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-code-coverage-key.png)

##### Add CODECLIMATE_REPO_TOKEN to env variables

```bash
export CODECLIMATE_REPO_TOKEN=XXXXXXXXXXXX
```

##### Add config to the very first line of test_spec

```bash
nano test/test_helper.rb
```

```ruby
require "codeclimate-test-reporter"
CodeClimate::TestReporter.start
...
```

##### Run tests

```bash
rake test test
```

##### Check Result

![Code Climate Feed](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-feed.png)

##### Export Code Climate Key to Travis

```bash
travis env set CODECLIMATE_REPO_TOKEN $CODECLIMATE_REPO_TOKEN -r jp7internet/rails-apz
travis restart
```

##### Ignore coverage directory for commits

```bash
echo /coverage >> .gitignore
```

##### Add continuous integration to Git

```bash
git add .
git commit -m "Add continuous integration with Travis and Code Climate"
git push
```

##### Wait a moment and check if travis is started

```bash
travis whatsup
```

##### Check the results and if code coverage report was sent

![Travis Send Coverage](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/travis-send-coverage.png)

##### Next step: [Deploy and Monitoring](https://github.com/jp7internet/rails-apz/wiki/Deploy-and-Monitoring)
