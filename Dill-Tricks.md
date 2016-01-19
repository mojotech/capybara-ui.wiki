Some lesser known and lesser needed Dill techniques.

## Convert a Capybara node into a Dill list item.

```ruby
  node = Capybara.locate(:css, '#name')
  name_item = item_for(node)
```