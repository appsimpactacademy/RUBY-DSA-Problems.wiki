### I have a Rails application with three models: Employee, Admin, and Manager. For each of these models, I have used separate Devise setups. Additionally, these three models have associations with other existing models.

### Now, I want to replace the three separate Devise setups with a single Devise resource. How can I achieve this?

To replace three separate Devise setups (for Employee, Admin, and Manager) with a single Devise resource, you can consolidate them into a single User model and differentiate their roles using a column (e.g., role) in the users table. Here's how you can achieve this:

## 1. Add a Single User Model

If you don't already have a User model, generate one using Devise:
```ruby
rails generate devise User
```

This will create a User model with Devise configurations and migrations.

## 2. Add a role Column to the Users Table

Modify the users table to include a role column to differentiate between Employee, Admin, and Manager.

Generate a migration:

```ruby
rails generate migration AddRoleToUsers role:string
```

Run the migration:

```ruby
rails db:migrate
```

You can also set a default role if needed (e.g., employee)

## 3. Migrate Data from Old Models

You need to migrate the existing data from the employees, admins, and managers tables to the users table. Write a Rake task or a script for this.

Example Rake task can be like this:

```ruby
namespace :migrate do
  desc "Migrate data to users table"
  task migrate_users: :environment do
    Employee.find_each do |employee|
      User.create!(
        email: employee.email,
        encrypted_password: employee.encrypted_password,
        role: 'employee',
        # Copy any other necessary fields
      )
    end

    Admin.find_each do |admin|
      User.create!(
        email: admin.email,
        encrypted_password: admin.encrypted_password,
        role: 'admin',
        # Copy any other necessary fields
      )
    end

    Manager.find_each do |manager|
      User.create!(
        email: manager.email,
        encrypted_password: manager.encrypted_password,
        role: 'manager',
        # Copy any other necessary fields
      )
    end
  end
end
```

Run the task:

```ruby
rake migrate:migrate_users
```

## 4. Update Associations

Update your models that were previously associated with Employee, Admin, or Manager to now reference User instead.

For example:

```ruby
class Project < ApplicationRecord
  belongs_to :user # instead of belongs_to :employee
end
```

## 5. Update Devise Configuration
Update your Devise routes to use the User model:

In config/routes.rb:

```ruby
devise_for :users
```
or

```ruby
devise_for :users, controllers: {
	sessions: 'users/sessions',
	registrations: 'users/registrations'
}
```

Remove the separate Devise setups for Employee, Admin, and Manager.

## 6. Add Role-Based Authorization

You can use gems like Pundit or CanCanCan for role-based authorization. Alternatively, you can also implement a simple method in the User model for each possible role:

```ruby
class User < ApplicationRecord
  # other implementations
  def admin?
    role == "admin"
  end

  def manager?
    role == "manager"
  end

  def employee?
    role == "employee"
  end
end
```

## 7. Update Controllers

Refactor your controllers to use the User model and add authorization logic where necessary.

For example:

```ruby
class ProjectsController < ApplicationController
  # use following
  before_action :authenticate_user!

  # previously you might have
  # before_action :authenticate_admin!
  # before_action :authenticate_employee!
  # before_action :authenticate_manager!

  def index
    @projects = if current_user.admin?
                  Project.all
                else
                  current_user.projects
                end
  end
end
```

## 8. Test Your Application

* Ensure all migrations are complete.
* Verify the associations are working as expected.
* Test user login and role-based access control.
* Remove old models (Employee, Admin, and Manager) after confirming the migration.

## 9. Remove Old Models

Once everything is working correctly, you can safely remove the Employee, Admin, and Manager models along with their corresponding tables.

```ruby
rails destroy model Employee
rails destroy model Admin
rails destroy model Manager
```

or to delete all devise resource for employee, admin or manager you can do this like:

```ruby
rails destroy devise Employee
rails destroy devise Admin
rails destroy devise Manager
```

## Final Notes

* Ensure all existing references to the old models in your code are updated to use User.
* Backup your database before performing the migration.
* Update any test cases to reflect the new setup.


This approach simplifies your authentication setup and makes it easier to manage roles in the future.