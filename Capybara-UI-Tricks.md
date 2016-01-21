Some lesser known and lesser needed Capybara-UI techniques.

## Convert a Capybara node into a Capybara-UI list item.

```ruby
  node = Capybara.locate(:css, '#name')
  name_item = item_for(node)
```