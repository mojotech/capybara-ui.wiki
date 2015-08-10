# Adding errors to be rescued by `eventually`

Dill rescues all errors that subclass StandardError by default. However, some libraries have custom errors that subclass Exception. These errors will not be caught by `eventually`. To add additional errors, add the following to your configuration file:

```
  Dill.rescuable_errors << RSpec::Expectations::ExpectationNotMetError
```