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




