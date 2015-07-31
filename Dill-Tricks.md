Some lesser known and lesser needed Dill techniques.

Convert a Capybara node into a Dill list item.

```ruby
  node = Capybara.find_button('Send')
  button = item_for(node)
```