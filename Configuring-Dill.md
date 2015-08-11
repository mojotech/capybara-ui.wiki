## Add rescuable errors

Dill rescues all errors that subclass StandardError by default. However, some libraries have custom errors that subclass Exception. These errors will not be caught by `eventually`.

To add your custom errors, follow these steps.

##### 1. Ensure your gemfile points to the correct repository

```ruby
# gemfile
require 'dill', github: 'mojotech/dill', require: false
```

##### 2. Ensure you have the most recent codebase

```
$ bundle update dill
```

##### 3. Add your errors in your configuration file.

```ruby
# configuration file, e.g. features/support/env.rb
Dill::Checkpoint.rescuable_errors << RSpec::Expectations::ExpectationNotMetError
```