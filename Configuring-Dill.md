## Add rescuable errors

Dill rescues all errors that subclass StandardError by default. However, some libraries have custom errors that subclass Exception. These errors will not be caught by `eventually`. To add your custom errors, follow these steps.

1. Make sure you have the most recent version of Dill.

```ruby
# gemfile
require 'dill', github: 'mojotech/dill', require: false
```

```ruby
# configuration file, e.g. features/support/env.rb
Dill::Checkpoint.rescuable_errors << RSpec::Expectations::ExpectationNotMetError
```