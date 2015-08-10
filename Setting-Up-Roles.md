## In Cucumber

Given a role file in `features/support/roles/` called `admin_user.rb` that looks like this:

```ruby
  module Roles
    class AdminUser < Dill::Role
      def speak
        "I exist!"
      end
    end
  end
```

In your `features/support` file, add a file called `roles.rb` and define your admin user role.

```ruby
module Roles
  class << self
    def admin_user
      AdminUser.new
    end
  end

  def roles
    Roles
  end
end

World Roles
```

You can now access your admin user in your Cucumber steps with:

```ruby
roles.admin_user.speak #=> "I exist!"
```