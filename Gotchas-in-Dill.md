# Gotchas in Dill
A brief tour of some of the more common mistakes one might make in Dill.

## StaleElementError
Don't store Dill elements in a variable and then expect that variable to work later on.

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
```