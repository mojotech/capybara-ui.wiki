Suggestions for success and happiness in the Dill world.

## Keep Widgets Skinny
Widgets can grow fat with custom methods and sub widgets, which can lead to more complex code. For example:

```ruby
# an overly complex widget
list :todo_items, '.todo-items', do
  widget :todo_item, '.todo-item'

  def find_item(text)
    root.items.detect { |item| item.text == text }
  end
end

def select_item(text)
  widget(:todo_items).find_item(text).click
end
```

This example has an additional drawback, in that if you are adding items to the list via javascript, your `find_item` method will not wait for the new item to appear.

> As a general rule, if you're implementing an element finder in Dill, reach for a Proc instead.

We can improve this example by focusing instead on the list *items*, resulting in less code and a widget that waits to find any asynchronously added list items.

```ruby
# a better widget
widget :todo_item, -> (text) ['.todo-item', text: text]

def select_item(text)
  click :todo_item, text
end
```

Our new widget also works nicely with `see` in RSpec.

```ruby
expect(roles.user).to see :todo_item, 'Buy Milk'
```

## Avoid Nested Widgets
Nested widgets often seem like the best way to handle a problem. This is how my DOM is organized, why shouldn't my widgets be organized like this, too? By not nesting widgets, we gain a clarity in our code, even if our widget declarations start to seem a bit redundant. Additionally, Dill's waiting behavior does not engage when calling nested widgets.

```ruby
# with nested widgets - avoid this pattern if at all possible
widget :container, -> (klass) { [".row #{klass}"] } do
  widget :nested_element, '.nested-element'
end

# does not wait for :nested-element widget to appear
widget(:container).click :nested-element
```

```ruby
# eliminate the nesting
widget :nested-element, -> (klass) { [".row #{klass}"] }

# now Dill will wait for the element to appear before clicking it
click :nested-element
```

## Role Methods Are for Business Logic
See [setting up Dill](https://github.com/mojotech/dill/wiki/Setting-Up-Dill) for more info.

Role methods allow you to define clear steps your role may take, and act as a form of documentation for how the code works.

```ruby
# rspec example
feature 'when a user creates a new todo item' do
  let(:user) { roles.user }

  scenario 'with valid information, the item appears in the list' do
    user.view_new_item_page
    user.create_item('Buy Milk')
    
    expect(user).to see :todo_item, 'Buy Milk'
  end
end
```