Adding Administrators
=====================

For the moment you'll have to add administrators through the rails console. When you're in, just do the following:

```ruby
u = User.where(:username => "onidhere").first
u.group_list = "admin"
u.save
```