**Answers**

## 7.1.1 Debug and Rails environments

**1. Visit /about in your browser and use the debug information to determine the controller and action of the params hash.**
```
controller: static_pages
action: contact
```

**2. In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes.**
```
> user = User.first
  User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "John John", email: "felipe.kosouski@gmail.com", created_at: "2018-04-15 23:23:41", updated_at: "2018-04-16 01:39:19", password_digest: "$2a$10$ewSGHoM4Js/XLbu.9mDKQOItzL/UV6geLy05PRd/BfZ..."> 

> puts user.attributes.to_yaml
---
id: 1
name: John John
email: felipe.kosouski@gmail.com
created_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &1 2018-04-15 23:23:41.567708000 Z
  zone: &2 !ruby/object:ActiveSupport::TimeZone
    name: Etc/UTC
  time: *1
updated_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &3 2018-04-16 01:39:19.415322000 Z
  zone: *2
  time: *3
password_digest: "$2a$10$ewSGHoM4Js/XLbu.9mDKQOItzL/UV6geLy05PRd/BfZagqSNpml2m"
 => nil 
2.5.0 :005 > y user.attributes
---
id: 1
name: John John
email: felipe.kosouski@gmail.com
created_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &1 2018-04-15 23:23:41.567708000 Z
  zone: &2 !ruby/object:ActiveSupport::TimeZone
    name: Etc/UTC
  time: *1
updated_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &3 2018-04-16 01:39:19.415322000 Z
  zone: *2
  time: *3
password_digest: "$2a$10$ewSGHoM4Js/XLbu.9mDKQOItzL/UV6geLy05PRd/BfZagqSNpml2m"
 => nil 
```

## 7.1.2 A Users resource

**1. Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.**
```
<p>Name: <%= @user.name %></p>
<p>Email: <%= @user.email %></p>
<p>Created At: <%= @user.created_at %></p>
<p>Updated At: <%= @user.updated_at %></p>
 
```

**2. Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser?**
```
<p>Hora: <%= Time.now %></p>

The time updates based on what hour is.
```

## 7.1.3 Debugger

**1. With the debugger in the show action as in Listing 7.6, hit /users/1. Use puts to display the value of the YAML form of the params hash. Hint: Refer to the relevant exercise in Section 7.1.1.1. How does it compare to the debug information shown by the debug method in the site template?**

`It look exactly de same as the debug output in the HTML`
```
Started GET "/users/1" for 127.0.0.1 at 2018-04-18 15:10:28 -0300
Processing by UsersController#show as HTML
  Parameters: {"id"=>"1"}
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
Return value is: nil

[1, 9] in /home/felipe/Documentos/Web5/sample_app/app/controllers/users_controller.rb
   1: class UsersController < ApplicationController
   2:   def new
   3:   end
   4: 
   5:   def show
   6:     @user = User.find(params[:id])
   7:     debugger
=> 8:   end
   9: end
(byebug) puts params.to_yaml
--- !ruby/object:ActionController::Parameters
parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess
  controller: users
  action: show
  id: '1'
permitted: false
nil
(byebug) 
```

**2. Put the debugger in the User new action and hit /users/new. What is the value of @user?**
```
Started GET "/users/new" for 127.0.0.1 at 2018-04-18 15:14:14 -0300
Processing by UsersController#new as HTML
Return value is: nil

[1, 9] in /home/felipe/Documentos/Web5/sample_app/app/controllers/users_controller.rb
   1: class UsersController < ApplicationController
   2:   def new
   3:     debugger
=> 4:   end
   5: 
   6:   def show
   7:     @user = User.find(params[:id])
   8:   end
   9: end
(byebug) @user
nil
```

## 7.1.4 A Gravatar image and a sidebar

**1. Associate a Gravatar with your primary email address if you haven’t already. What is the MD5 hash associated with the image?**
```
> email = "felipe.kosouski@gmail.com"
 => "felipe.kosouski@gmail.com" 
> Digest::MD5::hexdigest(email.downcase)
 => "5280f62ab6e324be439e519f83a63ec2" 
```

**2. Verify that the code in Listing 7.12 allows the gravatar_for helper defined in Section 7.1.4 to take an optional size parameter, allowing code like gravatar_for user, size: 50 in the view. (We’ll put this improved helper to use in Section 10.3.1.)**
```
The code in listing 7.12 works on manipulating the image size.
```

**3.The options hash used in the previous exercise is still commonly used, but as of Ruby 2.0 we can use keyword arguments instead. Confirm that the code in Listing 7.13 can be used in place of Listing 7.12. What are the diffs between the two?**
```
The code in listing 7.13 is confirmed to be able to change image size and be used in place of listing 7.12
```

## 7.2.1 Using form_for

**1. In Listing 7.15, replace :name with :nome. What error message do you get as a result?**
```
undefined method `nome' for #<User:0x00007fd8fa7ee778>
Did you mean?  name
```

**2. Confirm by replacing all occurrences of f with foobar that the name of the block variable is irrelevant as far as the result is concerned. Why might foobar nevertheless be a bad choice?**
```
<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <%= form_for(@user) do |foobar| %>
      <%= foobar.label :name %>
      <%= foobar.text_field :name %>

      <%= foobar.label :email %>
      <%= foobar.email_field :email %>

      <%= foobar.label :password %>
      <%= foobar.password_field :password %>

      <%= foobar.label :password_confirmation, "Confirmation" %>
      <%= foobar.password_field :password_confirmation %>

      <%= foobar.submit "Create my account", class: "btn btn-primary" %>
    <% end %>
  </div>
</div>

Foobar works as expected, but it would be a bad choice because it doesn't relate to a form, while f, can be easily related do Form
```

## 7.2.2 Signup form HTML

**1. Learn Enough HTML to Be Dangerous, in which all HTML is written by hand, doesn’t cover the form tag. Why not?**
```
The Learn Enough HTML to Be Dangerous tutorial doesn't include forms because it does note include any example of a server-side component, which in most examples, is required to demonstrate the functionality of a form tag
```

## 7.3.2 Strong parameters

**1. By hitting the URL /signup?admin=1, confirm that the admin attribute appears in the params debug information.**
```
--- !ruby/object:ActionController::Parameters
parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess
  admin: '1'
  controller: users
  action: new
permitted: false
```

## 7.3.3 Signup error messages

**1. Confirm by changing the minimum length of passwords to 5 that the error message updates automatically as well.**
```
validates :password, presence: true, length: { minimum: 5 }

Email is invalid
Password can't be blank
Password is too short (minimum is 5 characters)
```

**2. How does the URL on the unsubmitted signup form (Figure 7.12) compare to the URL for a submitted signup form (Figure 7.18)? Why don’t they match?**
```
Because the signup route is pointed to 'users#new', but the call to render the 'new' view from the create action results in the route being /users
```

## 7.3.4 A test for invalid submission

**1. Write a test for the error messages implemented in Listing 7.20. How detailed you want to make your tests is up to you; a suggested template appears in Listing 7.25.**
```
class UsersSignupTest < ActionDispatch::IntegrationTest
  test "invalid signup information" do
    get signup_path
    assert_no_difference 'User.count' do
      post users_path, params: { user: { name:  "",
                                         email: "user@invalid",
                                         password:              "foo",
                                         password_confirmation: "bar" } }
    end
    assert_template 'users/new'
    assert_select 'div#error_explanation'
    assert_select 'div.alert.alert-danger'
    assert_select "li", "Name can't be blank"
    assert_select "li", "Email is invalid"
    assert_select "li", "Password confirmation doesn't match Password"
  end
```

**2. The URLs for an unsubmitted signup form and for a submitted signup form are /signup and /users, respectively, which don’t match. This is due to our use of a custom named route in the former case (added in Listing 5.43) and a default RESTful route in the latter case (Listing 7.3). Resolve this discrepancy by adding the code shown in Listing 7.26 and Listing 7.27. Submit the new form to confirm that both cases now use the same /signup URL. Are the tests still green? Why?**
```
The tests are still green because pointing post /signup to users#create just create another route for the same path and it does not invalidate the use of post /users to trigger the users#create action.
```

**3. Update the post in Listing 7.25 to use the new URL from the previous exercise. Confirm that the tests are still green.**
```
post signup_path, params: { user: { name:  "",
                                         email: "user@invalid",
                                         password:              "foo",
                                         password_confirmation: "bar" } }

Tests still green
```

**4. Confirm by reverting Listing 7.27 to its previous form (Listing 7.20) that the tests are still green. This is a problem, because the URL being posted to isn’t right. Add an assert_select to the test in Listing 7.25 to catch this bug and get to red, then change the form back to Listing 7.27 to get the tests green again. Hint: Test for the presence of ’form[action="/signup"]’ before posting to the form in the test.**
```
Tests still green

Finished in 0.79832s
19 tests, 45 assertions, 0 failures, 0 errors, 0 skips

assert_select 'form[action="/signup"]'

> rails test
F 19/13: [====================================                  ] 68% Time: 00:00:00,  ETA: 00:00:00

Failure:
UsersSignupTest#test_invalid_signup_information [/home/felipe/Documentos/Web5/sample_app/test/integration/users_signup_test.rb:13]:
Expected at least 1 element matching "form[action="/signup"]", found 0..
Expected 0 to be >= 1.

and after putting the <%= form_for(@user, url: signup_path) do |f| %> back to new.html.erb

> rails test
Finished in 0.79340s
19 tests, 46 assertions, 0 failures, 0 errors, 0 skips
```

## 7.4.1 The finished signup form

**1. Using the Rails console, verify that a user is in fact created when submitting valid information.**
```
> user = User.find(2)
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
 => #<User id: 2, name: "Teste123", email: "example@email.com", created_at: "2018-04-19 17:55:33", updated_at: "2018-04-19 17:55:33", password_digest: "$2a$10$7V8yv0mo5ZP/MCWcLBHxvu5j7q6wdhoz3RXLs6VvJjt..."> 
```

**2. Confirm by updating Listing 7.28 and submitting a valid user that redirect_to user_url(@user) has the same effect as redirect_to @user.**
```
Putting redirect_to user_url(@user) in the create action, after checking if @user.save is true, redirects to the user show page, exactly in the same way as redirect to @user.
```

## 7.4.2 The flash

**1. In the console, confirm that you can use interpolation (Section 4.2.2) to interpolate a raw symbol. For example, what is the return value of "#{:success}"?**
```
> "#{:success}"
 => "success" 
```

**2. How does the previous exercise relate to the flash iteration shown in Listing 7.30?**
```
The div that contains the flash messages could be rewritten like this

<div class="<%= "alert alert-#{message_type}" %>"></div>
```

## 7.4.3 The first signup

**1. Using the Rails console, find by the email address to double-check that the new user was actually created. The result should look something like Listing 7.32.**
```
> User.find_by(email: "example@railstutorial.org")
  User Load (0.6ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "example@railstutorial.org"], ["LIMIT", 1]]
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-19 18:22:16", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj..."> 
```

**2. Create a new user with your primary email address. Verify that the Gravatar correctly appears.**
[See screenshot](https://imgur.com/CLfNnQq)

## 7.4.4 A test for valid submission

**1. Write a test for the flash implemented in Section 7.4.2. How detailed you want to make your tests is up to you; a suggested ultra-minimalist template appears in Listing 7.34, which you should complete by replacing FILL_IN with the appropriate code. (Even testing for the right key, much less the text, is likely to be brittle, so I prefer to test only that the flash isn’t empty.)**
```
assert_not flash.empty?

> rails test
Finished in 0.78285s
20 tests, 49 assertions, 0 failures, 0 errors, 0 skips
```

**2. As noted above, the flash HTML in Listing 7.31 is ugly. Verify by running the test suite that the cleaner code in Listing 7.35, which uses the Rails content_tag helper, also works.**
```
<% flash.each do |message_type, message| %>
   <%= content_tag(:div, message, class: "alert alert-#{message_type}") %>
<% end %>

> rails test
Finished in 0.81028s
20 tests, 49 assertions, 0 failures, 0 errors, 0 skips
```

**3. Verify that the test fails if you comment out the redirect line in Listing 7.28.**
```
def create
    @user = User.new(user_params)
    if @user.save
      flash[:success] = "Welcome to the sample App!"
  >>  #redirect_to @user
    else
      render 'new'
    end
  end

> rails test
E 20/13: [===================================                   ] 65% Time: 00:00:00,  ETA: 00:00:00

Error:
UsersSignupTest#test_valid_signup_information:
RuntimeError: not a redirect! 204 No Content
    test/integration/users_signup_test.rb:29:in `block in <class:UsersSignupTest>'
```

**4. Suppose we changed @user.save to false in Listing 7.28. How does this change verify that the assert_difference block is testing the right thing?**
```
If @user.save was false, the validations are catching wrong user information that is trying to be saved, and we could be sure of this by noting that the User.count it not one more than it was before
```

## 7.5.3 Production deployment

**1. Confirm on your browser that the SSL lock and https appear.**
[See Screenshot](https://imgur.com/QhNqZ7i)

**2. Create a user on the production site using your primary email address. Does your Gravatar appear correctly**
[See Screenshot](https://imgur.com/ySzKE7U)