Some lesser known and lesser needed Dill techniques.

## Convert a Capybara node into a Dill list item.

```ruby
  node = Capybara.locate(:css, '#name')
  name_item = item_for(node)
```

## Custom Dill 'See' methods
Without any definition, `see` automatically works in RSpec with any widget, and checks for the presence of that widget on the page, allowing you to define a widget and check its presence as simply as this.

```ruby
  widget :error, '.alert-danger'

  # in your test
  expect(role).to see :error
```

You can pass arguments to a widget with a Proc as well.

```ruby
  widget :error, -> (text) { ['.alert-danger', text: text] }

  # in your test
  expect(role).to see :error, 'Username is required.'
```

If you want to define a more complex see method, define a method in your role that:

  * begins with the word 'see'
  * ends with a question mark

```ruby
  def see_my_custom_data?(data)
    ...
  end

  # in your test
  expect(role).to see :my_custom_data, data
```