If something's missing, please add. If something's wrong, please fix. Thanks!

```ruby
# widget declarations
## class
widget :todo_item, '.todo-item'
## xpath
widget :todo_item, [:xpath, '(//*[@class="todo_item"])[1]']
## with proc
widget :link_to, -> (path) { ["a[href='#{path}']"] }
widget :error, -> (text) { ['.alert-danger', text: text] }


# forms
## submission
submit :form_widget, changes
submit :form_widget, field1: 'Value1', field2: 'Value2'

widget(:form_widget).submit_with(changes)
widget(:form_widget).submit_with(field1: 'Value1', field2: 'Value2')

## declarations
form :form_with_everything, '.form-with-everything' do
  text_field :text_widget, 'text_field_name'
  text_field :text_widget, ['.text-field-class'],
  select :select_widget, 'select_field_name'
  check_box :check_box_widget, 'check_box_field_name'
  widget :generic_field, '.generic-field-class'
  # currently no support for radio buttons
end

```