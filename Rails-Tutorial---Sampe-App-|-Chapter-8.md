**Answers**

## 8.1.1 Sessions controller

**1. What is the difference between GET login_path and POST login_path?**
```
The GET login_path is used to render the view for the login form, and the POST login_path is used to send a post request when the user submits the login form, creating a new session
```

**2. By piping the results of rails routes to grep, list all the routes associated with the Users resource. Do the same for Sessions. How many routes does each resource have? Hint: Refer to the section on grep in Learn Enough Command Line to Be Dangerous.**
```
$ rails routes | grep 'users#'
   signup GET    /signup(.:format)         users#new
          POST   /signup(.:format)         users#create
    users GET    /users(.:format)          users#index
          POST   /users(.:format)          users#create
 new_user GET    /users/new(.:format)      users#new
edit_user GET    /users/:id/edit(.:format) users#edit
     user GET    /users/:id(.:format)      users#show
          PATCH  /users/:id(.:format)      users#update
          PUT    /users/:id(.:format)      users#update
          DELETE /users/:id(.:format)      users#destroy

$ rails routes | grep 'sessions#'
    login GET    /login(.:format)          sessions#new
          POST   /login(.:format)          sessions#create
   logout DELETE /logout(.:format)         sessions#destroy

$ rails routes | grep 'users#' | wc -l
10

$ rails routes | grep 'sessions#' | wc -l
3
```

## 8.1.2 Login form

**1. Submissions from the form defined in Listing 8.4 will be routed to the Session controller’s create action. How does Rails know to do this? Hint: Refer to Table 8.1 and the first line of Listing 8.5.**
```
Because in the form_for we defined the key url: and the value login_path to the hash, causing the URL to be posting to /login. And in the routes file we defined that the post to /login is routed to the create action in the sessions controller.
```

## 8.1.3 Finding and authenticating a user

**1. Using the Rails console, confirm each of the values in Table 8.2. Start with user = nil, and then use user = User.first. Hint: To coerce the result to a boolean value, use the bang-bang trick from Section 4.2.3, as in !!(user && user.authenticate(’foobar’)).**
```
> user = nil
 => nil 

> !!(user && user.authenticate('foobar'))
 => false 

> user = User.first
  User Load (6.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-19 18:22:16", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj..."> 

> !!(user && user.authenticate('foobar'))
 => false 

> !!(user && user.authenticate('123456'))
 => true 

```

## 8.1.4 Rendering with a flash message

**1. Verify in your browser that the sequence from Section 8.1.4 works correctly, i.e., that the flash message disappears when you click on a second page.**
```
Verified that the flash message disappear when you click on a second page
```

## 8.2.1 The log_in method

**1. Log in with a valid user and inspect your browser’s cookies. What is the value of the session content? Hint: If you don’t know how to view your browser’s cookies, Google for it (Box 1.1).**
```
Found on the developers panel inside the Application pane. The value for session content is TzlZdklLeUxJU0t6ZFU0TXk0WmI1UGVpUjV6ZE4vWEtqLzJtTHJydGI2U1VKODE5VGdkZWJiSnRqWmNiaEROVC90SG1jbzZNbkRiS1hMaDNZcUJuc1FNV29sUXBIQ002UXJScDQvWUExWUpQem9MTXlXdVFwV2NnaGw5dGN1ZFpLcDFDc1cybG9ORVJwaURaeFNSM2RNQkYydDBmN2lQU2lTakpncDNZVDVRPS0tdTVaZFJIRCs0aFBqTmd1cjd2a29iQT09--99b7a90e5505670c0e87c2648280c9d087e66007
```
[See ScreenShot](https://imgur.com/hHvckNK)

**2. What is the value of the Expires attribute from the previous exercise?**
```
The value for the Expires attribute is 1969-12-31T23:59:59.000Z
```

## 8.2.2 Current user

**1. Confirm at the console that User.find_by(id: ...) returns nil when the corresponding user doesn’t exist.**
```
> User.find_by(id: 1213)
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1213], ["LIMIT", 1]]
 => nil 
```

**2. In a Rails console, create a session hash with key :user_id. By following the steps in Listing 8.17, confirm that the ||= operator works as required.**
```
> session = {}
 => {} 
> session[:user_id] = nil
 => nil 

> @current_user ||= User.find_by(id: session[:user_id])
  User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" IS NULL LIMIT ?  [["LIMIT", 1]]
 => nil 

> session[:user_id] = User.first.id
  User Load (0.5ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => 1 

> @current_user ||= User.find_by(id: session[:user_id])
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-19 18:22:16", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj..."> 

> @current_user ||= User.find_by(id: session[:user_id])
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-19 18:22:16", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj..."> 
```

## 8.2.3 Changing the layout links

**1. Using the cookie inspector in your browser (Section 8.2.1.1), remove the session cookie and confirm that the layout links revert to the non-logged-in state.**
`After clearing the session cookies in the browser and reload the page, the menu changes to it's non logged state`
[See Screenshot](https://imgur.com/gjfmEYO)

**2. Log in again, confirming that the layout links change correctly. Then quit your browser and start it again to confirm that the layout links revert to the non-logged-in state. (If your browser has a “remember where I left off” feature that automatically restores the session, be sure to disable it in this step (Box 1.1).)**
`Logged in again`
[See Screenshot](https://imgur.com/aXjs1nA)

`Left the browser and opened again.... non logged user links`
[See Screenshot](https://imgur.com/yS4Q3fX)

## 8.2.4 Testing layout changes

**1. Delete the bang ! in the Session helper’s logged_in? method and confirm that the test in Listing 8.23 is red.**
```
def logged_in?
    current_user.nil?
end

$ rails test test/integration/users_login_test.rb
FAIL["test_login_with_valid_information", Minitest::Result, 0.6799151059999531]
 test_login_with_valid_information#Minitest::Result (0.68s)
        Expected exactly 0 elements matching "a[href="/login"]", found 1..
        Expected: 0
          Actual: 1
        test/integration/users_login_test.rb:16:in `block in <class:UsersLoginTest>'

  1/1: [======================================================] 100% Time: 00:00:00, Time: 00:00:00
F

Failure:
UsersLoginTest#test_login_with_valid_information [/home/felipe/Documentos/Web5/sample_app/test/integration/users_login_test.rb:16]:
Expected exactly 0 elements matching "a[href="/login"]", found 1..
Expected: 0
  Actual: 1
```

**2. Restore the ! to get back to green.**
```
def logged_in?
    !current_user.nil?
end

$ rails test test/integration/users_login_test.rb
# Running:

  1/1: [======================================================] 100% Time: 00:00:00, Time: 00:00:00
.
Finished in 0.74608s
1 tests, 6 assertions, 0 failures, 0 errors, 0 skips
```

## 8.2.5 Login upon signup

**1. Is the test suite red or green if you comment out the log_in line in Listing 8.25?**
```
If we comment out the log_in @user line in listing 8.25, the tests will be red.

FAIL["test_valid_signup_information", Minitest::Result, 0.7061426170000686]
 test_valid_signup_information#Minitest::Result (0.71s)
        Expected false to be truthy.
        test/integration/users_signup_test.rb:31:in `block in <class:UsersSignupTest>'

F 22/3: [=======                                               ] 13% Time: 00:00:00,  ETA: 00:00:05

Failure:
UsersSignupTest#test_valid_signup_information [/home/felipe/Documentos/Web5/sample_app/test/integration/users_signup_test.rb:31]:
Expected false to be truthy.
```

**2. By using your text editor’s ability to comment out code, toggle back and forth between commenting out code in Listing 8.25 and confirm that the test suite toggles between red and green. (You will need to save the file between toggles.)**
```
It's confirmed that if we comment out that log_in line the tests will be red, and if we leave it there without commenting, the tests will be green.
```

## 8.3 Logging out

**1. Confirm in a browser that the “Log out” link causes the correct changes in the site layout. What is the correspondence between these changes and the final three steps in Listing 8.31?**
```
Verified that the logout link works as expected. Once the redirect happens, the Account drop-down is replaced by the Log in link, which is what gets asserted in the last three lines of the test.
```

**2. By checking the site cookies, confirm that the session is correctly removed after logging out.**
```
The session is correctly removed after the log out action
```