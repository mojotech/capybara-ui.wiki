A brief tour of some of the more common mistakes one might make in Dill.

## StaleElementReferenceError
Don't store Dill elements in a variable and then expect that variable to work later on. Especially on projects where there's a lot of ajax flying around.

```ruby
# in your role
def update_and_complete(current_name, new_name)
  item = widget(:todo_item, current_name)
  item.update(new_name)
  item.mark_completed
  click :clear_completed_items
  item
end

# in your test
old_item = role.update_and_complete('Buy Milk', 'Buy Whole Milk')

expect(old_item.name).not_to eq('Buy Milk')
# => StaleElementReferenceError
```

Instead, always call the widget. This also encourages you to make more, and skinnier, widgets.

```ruby
# in your role
def update_and_complete(current_name, new_name)
  submit :edit_todo_item, current_name, name: new_name
  click :complete_item, new_name
  click :clear_completed_items
end

# in your test
role.update_and_complete('Buy Milk', 'Buy Whole Milk')

expect(role).to see :todo_item, 'Buy Whole Milk'
expect(role).not_to see :todo_item, 'Buy Milk'
```

## 'eventually' does not work with all errors

```ruby
eventually(5) do
  puts "called"
  expect(1).to eq(2)
end

# => called
# => RSpec::Expectations::ExpectationNotMetError
```
`eventually` only catches errors that subclass StandardError. Any error that subclasses Exception will not be caught, unless you configure Dill to specifically catch that error. See [Configuring Dill](https://github.com/mojotech/dill/wiki/Configuring-Dill) for more.

Currently this includes the standard RSpec error, which is being addressed [here] (https://github.com/mojotech/dill/pull/103).

