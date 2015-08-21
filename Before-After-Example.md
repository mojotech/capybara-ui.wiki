Dill is a Capybara abstraction that helps to bring your testing language closer to your business language.

### Before Dill
```ruby
describe 'Admin' do
  it 'should be able to create a new user' do
    visit('/users/new')

    within(:css, "#new_user") do
      fill_in('Name', :with => 'Example Name')
      fill_in('Password', :with => 'Password')
      select('Blue', :from => 'Favorite Color')
      click_button('Submit')
    end

    within(:css, '.alert-success') do
      expect(page).to have_content('Example Name')
    end
  end
end
```

### After Dill
```ruby
describe 'Admin' do
  let(:role) { roles.admin }

  it 'should be able to create a new user' do
    role.navigate_to_new_user
    role.create_user(name: 'Example Name', password: 'Password, color: 'Blue')

    expect(role).to see :successfully_created_user, 'Example Name'
  end
end
```