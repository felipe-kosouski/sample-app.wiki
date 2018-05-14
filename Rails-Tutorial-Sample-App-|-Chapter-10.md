**Answers**

## 10.1 Updating users

**1. As noted above, there’s a minor security issue associated with using target="_blank" to open URLs, which is that the target site gains control of what’s known as the “window object” associated with the HTML document. The result is that the target site could potentially introduce malicious content, such as a phishing page. This is extremely unlikely to happen when linking to a reputable site like Gravatar, but it turns out that we can eliminate the risk entirely by setting the rel attribute (“relationship”) to "noopener" in the origin link. Add this attribute to the Gravatar edit link in Listing 10.2.**
```
<a href="http://gravatar.com/emails" target="_blank" rel="noopener">change</a>
```

**2. Remove the duplicated form code by refactoring the new.html.erb and edit.html.erb views to use the partial in Listing 10.5, as shown in Listing 10.6 and Listing 10.7. Note the use of the provide method, which we used before in Section 3.4.3 to eliminate duplication in the layout.3 (If you solved the exercise corresponding to Listing 7.27, this exercise won’t work exactly as written, and you’ll have to apply your technical sophistication to resolve the discrepancy. My suggestion is to use the variable-passing technique shown in Listing 10.5 to pass the needed URL from Listing 10.6 and Listing 10.7 to the form in Listing 10.5.)**
```
new.html.erb
<% provide(:title, 'Sign up') %>
<% provide(:button_text, 'Create my account') %>
<h1>Sign up</h1>
<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <%= render 'form', object: @user %>
  </div>
</div>

edit.html.erb
<% provide(:title, 'Edit user') %>
<% provide(:button_text, 'Save changes') %>
<h1>Update your profile</h1>
<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <%= render 'form', object: @user %>
    <div class="gravatar_edit">
      <%= gravatar_for @user %>
      <a href="http://gravatar.com/emails" target="_blank" rel="noopener">change</a>
    </div>
  </div>
</div>
```

## 10.1.2 Unsuccessful edits

**1. Confirm by submitting various invalid combinations of username, email, and password that the edit form won’t accept invalid submissions.**
```
It is confirmed that by submitting wrong values, the form doesn't accept them.
```

## 10.1.3 Testing unsuccessful edits

**1. Add a line in Listing 10.9 to test for the correct number of error messages. Hint: Use an assert_select (Table 5.2) that tests for a div with class alert containing the text “The form contains 4 errors.”**
```
assert_select 'div.alert.alert-danger', text: "The form contains 4 errors."
```

## 10.1.4 Successful edits (with TDD)

**1. Double-check that you can now make edits by making a few changes on the development version of the application.**
```
It is checked that the edit works.
```

**2. What happens when you change the email address to one without an associated Gravatar?**
```
The image changes to the default one.
```

## 10.2 Authorization

**1. As noted above, by default before filters apply to every action in a controller, which in our cases is an error (requiring, e.g., that users log in to hit the signup page, which is absurd). By commenting out the only: hash in Listing 10.15, confirm that the test suite catches this error.**
```
before_action :logged_in_user #, only: [:edit, :update]

>> rails test
Failure:
UsersControllerTest#test_should_get_new [/Users/felipekosouski/Workspace/Web5/sample-app/test/controllers/users_controller_test.rb:11]:
Expected response to be a <2XX: success>, but was a <302: Found> redirect to <http://www.example.com/login>
Response body: <html><body>You are being <a href="http://www.example.com/login">redirected</a>.</body></html>
```

## 10.2.2 Requiring the right user

**1. Why is it important to protect both the edit and update actions?**
```
To avoid conflicts and prevent unwanted users to edit information that doesn't belongs to them.
```

**2. Which action could you more easily test in a browser?**
```
I think it's the edit action, because if it doesn't works, the edit form will never be displayed correctly. 
```

## 10.2.3 Friendly forwarding

**1. Write a test to make sure that friendly forwarding only forwards to the given URL the first time. On subsequent login attempts, the forwarding URL should revert to the default (i.e., the profile page). Hint: Add to the test in Listing 10.29 by checking for the right value of session[:forwarding_url].**
```
test "successful edit with friendly forwarding" do
    get edit_user_path(@user)
    log_in_as(@user)
    assert_redirected_to edit_user_url(@user)
    name  = "Foo Bar"
    email = "foo@bar.com"
    patch user_path(@user), params: { user: { name:  name,
                                              email: email,
                                              password:              "",
                                              password_confirmation: "" } }
    assert_not flash.empty?
    assert_redirected_to @user
    @user.reload
    assert_equal name,  @user.name
    assert_equal email, @user.email
    log_in_as(@user)
    assert_redirected_to user_url(@user)
```

**2. Put a debugger (Section 7.1.3) in the Sessions controller’s new action, then log out and try to visit /users/1/edit. Confirm in the debugger that the value of session[:forwarding_url] is correct. What is the value of request.get? for the new action? (Sometimes the terminal can freeze up or act strangely when you’re using the debugger; use your technical sophistication (Box 1.1) to resolve any issues.)**
```
session[:forwarding_url] -> "http://0.0.0.0:3000/users/1/edit"

request.get? true
```

## 10.3 Showing all users

**1. We’ve now filled in all the links in the site layout. Write an integration test for all the layout links, including the proper behavior for logged-in and non-logged-in users. Hint: Use the log_in_as helper and add to the steps shown in Listing 5.32 .**
```
require 'test_helper'

class SiteLayoutTest < ActionDispatch::IntegrationTest
  test "layout_links" do
    get root_path
    assert_template 'static_pages/home'
    assert_select "a[href=?]", root_path, count: 2
    assert_select "a[href=?]", help_path
    assert_select "a[href=?]", about_path
    assert_select "a[href=?]", contact_path
    assert_select "a[href=?]", signup_path

    get contact_path
    assert_select "title", full_title("Contact")

    @user = users(:archer)
    log_in_as(@user)
    
    get root_path
    assert_template 'static_pages/home'
    assert_select "a[href=?]", root_path, count: 2
    assert_select "a[href=?]", help_path
    assert_select "a[href=?]", users_path
    assert_select "a[href=?]", user_path(@user)
    assert_select "a[href=?]", logout_path
    assert_select "a[href=?]", about_path
    assert_select "a[href=?]", contact_path
    assert_select "a[href=?]", signup_path

    get users_path
    assert_select "title", full_title("All users")

    get signup_path
    assert_select "title", full_title("Sign up")
  end
end
```

## 10.3.2 Sample users

**1. Verify that trying to visit the edit page of another user results in a redirect as required by Section 10.2.2.**
```
Trying to access another user's edit page redirects us back to the root page.
```

## 10.3.3 Pagination

**1. Confirm at the console that setting the page to nil pulls out the first page of users.**
```
Confirmed

> User.paginate(page: nil)
  User Load (1.2ms)  SELECT  "users".* FROM "users" LIMIT ? OFFSET ?  [["LIMIT", 11], ["OFFSET", 0]]
   (0.1ms)  SELECT COUNT(*) FROM "users"
 => #<ActiveRecord::Relation [#<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-05-14 02:22:50", updated_at: "2018-05-14 02:22:50", password_digest: "$2a$10$jdTpOtt94Fbt1irwLc4q0eYzLzwJzmaPhPWUF2CJ2iU...", remember_digest: nil>, #<User id: 2, name: "Geovany O'Kon", email: "example-1@railstutorial.org", created_at: "2018-05-14 02:22:50", updated_at: "2018-05-14 02:22:50", password_digest: "$2a$10$XlMuQRZGkHBCtMo/5UX4BONO1TmOzQKlq3adLRWo0My...", remember_digest: nil>, #<User id: 3, name: "Kelli Lockman IV", email: "example-2@railstutorial.org", created_at: "2018-05-14 02:22:50", updated_at: "2018-05-14 02:22:50", password_digest: "$2a$10$amJAsonjOJcMYci8wQjzsu5kdNmiSyNb5gtXcRvqxdP...", remember_digest: nil>, #<User id: 4, name: "Natasha Wintheiser", email: "example-3@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$/V5YjWopcxgZzvHPJbAZO.DrSF9spn2T2Bkm899/of0...", remember_digest: nil>, #<User id: 5, name: "Elna Oberbrunner", email: "example-4@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$M8/UkRJbW2t/nNlvnHt1MuQ.jKw6BJrxuUm7Heq6KgG...", remember_digest: nil>, #<User id: 6, name: "Zoey Emmerich", email: "example-5@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$VYk3JRQoUg9EoOwJ6nxSp.ZxgrVpn6LbjFW085I6V7n...", remember_digest: nil>, #<User id: 7, name: "Alize Goldner", email: "example-6@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$K00X10FYP5EpsLdUHAFFr.jt2ul8c4iruo/JxGTUIK4...", remember_digest: nil>, #<User id: 8, name: "Elyssa McLaughlin", email: "example-7@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$tvz86nm4P33Jq72JHoG5zeNEGyi2XVvFcTHGzFLYbLY...", remember_digest: nil>, #<User id: 9, name: "Louisa Luettgen", email: "example-8@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$3raktgleCtC6eQzZ4NFjoOZP89/rhAVe6bl3yc.Cb78...", remember_digest: nil>, #<User id: 10, name: "Imani Raynor", email: "example-9@railstutorial.org", created_at: "2018-05-14 02:22:51", updated_at: "2018-05-14 02:22:51", password_digest: "$2a$10$NCw73qvWa7BDz2SU9lYZ0OAfA1Bl1PO7PkV.wr8ZV9W...", remember_digest: nil>, ...]>
```

**2. What is the Ruby class of the pagination object? How does it compare to the class of User.all?**
```
> User.paginate(page: nil).class
 => User::ActiveRecord_Relation

> User.all.class
 => User::ActiveRecord_Relation

Both of them have the same father class
```

## 10.3.4 Users index test

**1. By commenting out the pagination links in Listing 10.45, confirm that the test in Listing 10.48 goes red.**
```
Failure:
UsersIndexTest#test_index_including_pagination [/Users/felipekosouski/Workspace/Web5/sample-app/test/integration/users_index_test.rb:12]:
Expected at least 1 element matching "div.pagination", found 0..
Expected 0 to be >= 1.
```

**2. Confirm that commenting out only one of the calls to will_paginate leaves the tests green. How would you test for the presence of both sets of will_paginate links? Hint: Use a count from Table 5.2.**
```
assert_select 'div.pagination', count: 2

>> rails test
Failure:
UsersIndexTest#test_index_including_pagination [/Users/felipekosouski/Workspace/Web5/sample-app/test/integration/users_index_test.rb:12]:
Expected exactly 2 elements matching "div.pagination", found 1..
Expected: 2
  Actual: 1
```

## 10.3.5 Partial refactoring

**1. Comment out the render line in Listing 10.52 and confirm that the resulting tests are red.**
```
<%#= render @users %>

>> rails test
Failure:
UsersIndexTest#test_index_including_pagination [/Users/felipekosouski/Workspace/Web5/sample-app/test/integration/users_index_test.rb:14]:
Expected at least 1 element matching "a[href="/users/14035331"]", found 0..
Expected 0 to be >= 1.
```

## 10.4 Deleting users

**1. By issuing a PATCH request directly to the user path as shown in Listing 10.56, verify that the admin attribute isn’t editable through the web. To be sure your test is covering the right thing, your first step should be to add admin to the list of permitted parameters in user_params so that the initial test is red.**
```
Tests were red after adding admin to the permitted params, and green after removing it.
```

## 10.4.2 The destroy action

**1. As the admin user, destroy a few sample users through the web interface. What are the corresponding entries in the server log?**
```
Started DELETE "/users/14" for 127.0.0.1 at 2018-05-14 00:57:34 -0300
Processing by UsersController#destroy as HTML
  Parameters: {"authenticity_token"=>"0KArx2LBWlKattpD6VBAIIcS6n+jcy+EdXwVXria92kcesnBtbZUIv+zL7vU8kXqJDmefqq4ltRRipSkgyIA1g==", "id"=>"14"}
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 14], ["LIMIT", 1]]
   (0.1ms)  begin transaction
  SQL (0.3ms)  DELETE FROM "users" WHERE "users"."id" = ?  [["id", 14]]
   (6.1ms)  commit transaction
Redirected to http://0.0.0.0:3000/users
Completed 302 Found in 10ms (ActiveRecord: 6.7ms)

Started DELETE "/users/7" for 127.0.0.1 at 2018-05-14 00:57:38 -0300
Processing by UsersController#destroy as HTML
  Parameters: {"authenticity_token"=>"S5BRYzg5q8aLLlTdcZU90ROUahY442JF/1xeEp83y4OHSrNl706ltu4roSVMNzgbsL8eFzEo2xXbqt/opI88PA==", "id"=>"7"}
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 7], ["LIMIT", 1]]
   (0.0ms)  begin transaction
  SQL (0.5ms)  DELETE FROM "users" WHERE "users"."id" = ?  [["id", 7]]
   (6.4ms)  commit transaction
Redirected to http://0.0.0.0:3000/users
Completed 302 Found in 10ms (ActiveRecord: 7.1ms)
```

## 10.4.3 User destroy tests

**1. By commenting out the admin user before filter in Listing 10.59, confirm that the tests go red.**
```
#before_action :admin_user, only: [:destroy]

Failure:
UsersControllerTest#test_should_redirect_destroy_when_logged_in_as_a_non-admin [/Users/felipekosouski/Workspace/Web5/sample-app/test/controllers/users_controller_test.rb:52]:
"User.count" didn't change by 0.
Expected: 34
  Actual: 33
```




