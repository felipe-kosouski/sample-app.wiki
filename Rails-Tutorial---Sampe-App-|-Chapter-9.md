**Answers**

## 9.1.1 Remember token and digest

**1. In the console, assign user to the first user in the database, and verify by calling it directly that the remember method works. How do remember_token and remember_digest compare?**
```
> user = User.first
  User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-19 18:22:16", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj...", remember_digest: nil> 

> user.remember
   (0.1ms)  begin transaction
  SQL (2.1ms)  UPDATE "users" SET "updated_at" = ?, "remember_digest" = ? WHERE "users"."id" = ?  [["updated_at", "2018-04-27 00:56:06.503800"], ["remember_digest", "$2a$10$tNiPeaJFwuMGzD.Ir4.VK.FrsTUagD6X9PbHNciOplf0.ppVFxqMy"], ["id", 1]]
   (99.9ms)  commit transaction
 => true 

> user.remember_token
 => "xz_l3ON6_pNyE430HKBzTA" 

> user.remember_digest
 => "$2a$10$tNiPeaJFwuMGzD.Ir4.VK.FrsTUagD6X9PbHNciOplf0.ppVFxqMy" 
```

**2. In Listing 9.3, we defined the new token and digest class methods by explicitly prefixing them with User. This works fine and, because they are actually called using User.new_token and User.digest, it is probably the clearest way to define them. But there are two perhaps more idiomatically correct ways to define class methods, one slightly confusing and one extremely confusing. By running the test suite, verify that the implementations in Listing 9.4 (slightly confusing) and Listing 9.5 (extremely confusing) are correct. (Note that, in the context of Listing 9.4 and Listing 9.5, self is the User class, whereas the other uses of self in the User model refer to a user object instance. This is part of what makes them confusing.)**
```
Listing 9.4

Finished in 1.94839s
22 tests, 62 assertions, 0 failures, 0 errors, 0 skips

Listing 9.5

Finished in 0.93323s
22 tests, 62 assertions, 0 failures, 0 errors, 0 skips

Both methods work correctly
```

## 9.1.2 Login with remembering

**1. By finding the cookie in your local browser, verify that a remember token and encrypted user id are present after logging in.**
[See Screenshot](https://imgur.com/eqFruum)

**2. At the console, verify directly that the authenticated? method defined in Listing 9.6 works correctly.**
```
> user = User.first
  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-04-19 18:22:16", updated_at: "2018-04-27 00:56:06", password_digest: "$2a$10$WFr2uw8MRmDeEDtbu9fGVuWUMjIx9lfYFmrkcpqzvyj...", remember_digest: "$2a$10$tNiPeaJFwuMGzD.Ir4.VK.FrsTUagD6X9PbHNciOplf..."> 

> user.authenticated?('notoken')
 => false 

> user.remember
   (0.1ms)  begin transaction
  SQL (1.9ms)  UPDATE "users" SET "updated_at" = ?, "remember_digest" = ? WHERE "users"."id" = ?  [["updated_at", "2018-04-27 03:27:35.510839"], ["remember_digest", "$2a$10$7XJ8JZk1FyB0XyZdAt6j6.Ios7xGst2FhX3ayOJ8YWsM1asJtKo1i"], ["id", 1]]
   (97.5ms)  commit transaction
 => true 

> user.authenticated?(user.remember_token)
 => true 
```

## 9.1.3 Forgetting users
`The remember_token and user_id are not there after logout`
[See Screenshot](https://imgur.com/LEAHMf4)

## 9.1.4 Two subtle bugs

**1. Comment out the fix in Listing 9.16 and then verify that the first subtle bug is present by opening two logged-in tabs, logging out in one, and then clicking “Log out” link in the other.**
```
Bug reproduced
```

**2. Comment out the fix in Listing 9.19 and verify that the second subtle bug is present by logging out in one browser and closing and opening the second browser.**
```
Bug Reproduced
```

**3. Uncomment the fixes and confirm that the test suite goes from red to green.**
```
Finished in 2.12530s
23 tests, 63 assertions, 0 failures, 0 errors, 0 skips
```

## 9.2 “Remember me” checkbox

**1. By inspecting your browser’s cookies directly, verify that the “remember me” checkbox is having its intended effect.**
```
The checkbox is working and it saves the remember_token and the user_id in the session cookies
```

**2. At the console, invent examples showing both possible behaviors of the ternary operator (Box 9.2).**
```
> user.name == 'Rails Tutorial' ? 'yes' : 'no its different'
 => "yes" 
> user.name != 'Rails Tutorial' ? 'yes' : 'no its different'
 => "no its different" 
```

## 9.3.1 Testing the “remember me” box

**1. As mentioned above, the application currently doesn’t have any way to access the virtual remember_token attribute in the integration test in Listing 9.25. It is possible, though, using a special test method called assigns. Inside a test, you can access instance variables defined in the controller by using assigns with the corresponding symbol. For example, if the create action defines an @user variable, we can access it in the test using assigns(:user). Right now, the Sessions controller create action defines a normal (non-instance) variable called user, but if we change it to an instance variable we can test that cookies correctly contains the user’s remember token. By filling in the missing elements in Listing 9.27 and Listing 9.28 (indicated with question marks ? and FILL_IN), complete this improved test of the “remember me” checkbox.**
```
def create
    @user = User.find_by(email: params[:session][:email].downcase)
    if @user && @user.authenticate(params[:session][:password])
      log_in @user
      params[:session][:remember_me] == '1' ? remember(@user) : forget(@user)
      redirect_to @user
    else
      flash.now[:danger] = 'Invalid email/password combination'
      render 'new'
    end
  end

test "login with remembering" do
    log_in_as(@user, remember_me: '1')
    assert_equal cookies['remember_token'], assigns(:user).remember_token
end

Finished in 1.01036s
25 tests, 66 assertions, 0 failures, 0 errors, 0 skips
```

## 9.3.2 Testing the remember branch

```
When removing the authenticated? from the line, the second test fails, as we can see below

ERROR["test_current_user_returns_nil_when_remember_digest_is_wrong", Minitest::Result, 0.6859148750008899]
 test_current_user_returns_nil_when_remember_digest_is_wrong#Minitest::Result (0.69s)
NoMethodError:         NoMethodError: undefined method `user' for #<SessionsHelperTest:0x0000000005939540>
        Did you mean?  users
            app/helpers/sessions_helper.rb:19:in `current_user'
            test/helpers/sessions_helper_test.rb:17:in `block in <class:SessionsHelperTest>'

E 27/6: [===========                                           ] 22% Time: 00:00:00,  ETA: 00:00:03

Error:
SessionsHelperTest#test_current_user_returns_nil_when_remember_digest_is_wrong:
NoMethodError: undefined method `user' for #<SessionsHelperTest:0x0000000005939540>
Did you mean?  users
    app/helpers/sessions_helper.rb:19:in `current_user'
    test/helpers/sessions_helper_test.rb:17:in `block in <class:SessionsHelperTest>'

So, it's testing the right code
```