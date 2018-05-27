**Answers**

## 11.1 Account activations resource

**1. Verify that the test suite is still green.**
```
Finished in 3.55360s
38 tests, 169 assertions, 0 failures, 0 errors, 0 skips
```

**2. Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.**
```
Because it will use resources from out of the app domain
```

## 11.1.2 Account activation data model

**1. Verify that the test suite is still green after the changes made in this section.**
```
$ rails test
Finished in 1.73661s
38 tests, 169 assertions, 0 failures, 0 errors, 0 skips
```

**2. By instantiating a User object in the console, confirm that calling the create_activation_digest method raises a NoMethodError due to its being a private method. What is the value of the user’s activation digest?**
```
user = User.first
  User Load (6.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-05-14 03:40:56", updated_at: "2018-05-14 03:40:56", password_digest: "$2a$10$JqSvRrsC13NLRIzS3F86CuaYSeZI289HSgsnz4jYtmg...", remember_digest: nil, admin: true, activation_digest: nil, activated: false, activated_at: nil>

> user.create_activation_digest
Traceback (most recent call last):
        1: from (irb):3
NoMethodError (private method `create_activation_digest' called for #<User:0x00007f9fe0ca6ac0>
Did you mean?  restore_activation_digest!)

The value is nil
```

**3. In Listing 6.34, we saw that email downcasing can be written more simply as email.downcase! (without any assignment). Make this change to the downcase_email method in Listing 11.3 and verify by running the test suite that it works.**
```
def downcase_email
    email.downcase!
end

$ rails test
Finished in 1.21497s
38 tests, 169 assertions, 0 failures, 0 errors, 0 skips
```

## 11.2.1 Mailer templates

**1. At the console, verify that the escape method in the CGI module escapes out the email address as shown in Listing 11.15. What is the escaped value of the string "Don’t panic!"?**
```
> CGI.escape('Don’t panic!')
 => "Don%E2%80%99t+panic%21"
```

## 11.2.2 Email previews1. 

**1. Preview the email templates in your browser. What do the Date fields read for your previews?**
```
Date:
Sun, 27 May 2018 03:07:35 +0000
```

## 11.2.3 Email tests

**1. Verify that the full test suite is still green.**
```
$ rails test
Finished in 1.63783s
39 tests, 178 assertions, 0 failures, 0 errors, 0 skips
```

**2. Confirm that the test goes red if you remove the call to CGI.escape in Listing 11.20.**
```
Removed CGI
assert_match user.email,  mail.body.encoded

$ rails test
F 39/0: [                                                                                                                  ] 0% Time: 00:00:00,  ETA: ??:??:??

Failure:
UserMailerTest#test_account_activation [/Users/felipekosouski/Workspace/Web5/sample-app/test/mailers/user_mailer_test.rb:14]:
Expected /michael@example\.com/ to match # encoding: US-ASCII
"\r\n----==_mimepart_5b0a22f6f1839_d663fee91c30e8c470af\r\nContent-Type: text/plain;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\nHi Michael Example,\r\n\r\nWelcome to the Sample App! Click on the link below to activate your account:\r\n\r\nhttp://example.com/account_activations/easiqFL8QPt9-HAuYxnHlw/edit?email=michael%40example.com\r\n\r\n----==_mimepart_5b0a22f6f1839_d663fee91c30e8c470af\r\nContent-Type: text/html;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\n<!DOCTYPE html>\r\n<html>\r\n  <head>\r\n    <meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\" />\r\n    <style>\r\n      /* Email styles need to be inline */\r\n    </style>\r\n  </head>\r\n\r\n  <body>\r\n    <h1>Sample App</h1>\r\n\r\n<p>Hi Michael Example,</p>\r\n\r\n<p>\r\n  Welcome to the Sample App! Click on the link below to activate your account:\r\n</p>\r\n\r\n<a href=\"http://example.com/account_activations/easiqFL8QPt9-HAuYxnHlw/edit?email=michael%40example.com\">Activate</a>\r\n  </body>\r\n</html>\r\n\r\n----==_mimepart_5b0a22f6f1839_d663fee91c30e8c470af--\r\n".
```

## 11.2.4 Updating the Users create action

**1. Sign up as a new user and verify that you’re properly redirected. What is the content of the generated email in the server log? What is the value of the activation token?**
```
After creating a user, we are redirected to the root page

UserMailer#account_activation: processed outbound mail in 26.4ms
Sent mail to felipe@example.com (3.1ms)
Date: Sun, 27 May 2018 11:24:24 -0300
From: noreply@example.com
To: felipe@example.com
Message-ID: <5b0abf98e031e_e0b3fe08259ac342316f@MacBook-Pro-de-Felipe.local.mail>
Subject: Account activation
Mime-Version: 1.0
Content-Type: multipart/alternative;
 boundary="--==_mimepart_5b0abf98dfa5f_e0b3fe08259ac3423095";
 charset=UTF-8
Content-Transfer-Encoding: 7bit


----==_mimepart_5b0abf98dfa5f_e0b3fe08259ac3423095
Content-Type: text/plain;
 charset=UTF-8
Content-Transfer-Encoding: 7bit

Hi Felipe Kosouski,

Welcome to the Sample App! Click on the link below to activate your account:

https://localhost:3000/account_activations/DobBbLyGS8hSpj7Zc-Wi2A/edit?email=felipe%40example.com

----==_mimepart_5b0abf98dfa5f_e0b3fe08259ac3423095
Content-Type: text/html;
 charset=UTF-8
Content-Transfer-Encoding: 7bit

<!DOCTYPE html>
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <style>
      /* Email styles need to be inline */
    </style>
  </head>

  <body>
    <h1>Sample App</h1>

<p>Hi Felipe Kosouski,</p>

<p>
  Welcome to the Sample App! Click on the link below to activate your account:
</p>

<a href="https://localhost:3000/account_activations/DobBbLyGS8hSpj7Zc-Wi2A/edit?email=felipe%40example.com">Activate</a>
  </body>
</html>

----==_mimepart_5b0abf98dfa5f_e0b3fe08259ac3423095--

Redirected to http://0.0.0.0:3000/
Completed 302 Found in 149ms (ActiveRecord: 6.9ms)

The value of the activation key is -> DobBbLyGS8hSpj7Zc-Wi2A
```

**2. Verify at the console that the new user has been created but that it is not yet activated.**
```
> User.find_by(name: "Felipe Kosouski")
  User Load (0.9ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "Felipe Kosouski"], ["LIMIT", 1]]
 => #<User id: 102, name: "Felipe Kosouski", email: "felipe@example.com", created_at: "2018-05-27 14:24:24", updated_at: "2018-05-27 14:24:24", password_digest: "$2a$10$//YFznVVDRRKFT7RorJHUeamCAct0UuVhybnCtsCYFP...", remember_digest: nil, admin: false, activation_digest: "$2a$10$MzVKgPnp/lb0Vs/0R7sQmO9i3S3FM0yVBacp.0R7coW...", activated: false, activated_at: nil>

activated: false
```

## 11.3.1 Generalizing the authenticated? method

**1. Create and remember new user at the console. What are the user’s remember and activation tokens? What are the corresponding digests?**
```
> user.remember
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "users" ("name", "email", "created_at", "updated_at", "remember_digest", "activation_digest") VALUES (?, ?, ?, ?, ?, ?)  [["name", "Teste"], ["email", "teste@example.com"], ["created_at", "2018-05-27 15:14:32.661428"], ["updated_at", "2018-05-27 15:14:32.661428"], ["remember_digest", "$2a$10$56gu7AAlDWXUu7O8bxJIjO1IagSGR4GJeTi3gIlwY/SWbVBn3eJ12"], ["activation_digest", "$2a$10$7WMekMlu9WWdmToIS.uXN.rAwz6rLqNIcUEMs/AVMxUEJVLzeySTO"]]
   (3.2ms)  commit transaction
 => true

remember_digest -> $2a$10$56gu7AAlDWXUu7O8bxJIjO1IagSGR4GJeTi3gIlwY/SWbVBn3eJ12
activation_digest -> $2a$10$7WMekMlu9WWdmToIS.uXN.rAwz6rLqNIcUEMs/AVMxUEJVLzeySTO
```

**2. Using the generalized authenticated? method from Listing 11.26, verify that the user is authenticated according to both the remember token and the activation token.**
```
> user.authenticated?(:activation, user.activation_token)
 => true

> user.authenticated?(:remember, user.remember_token)
 => true
```

## 11.3.2 Activation edit action

**1. Paste in the URL from the email generated in Section 11.2.4. What is the activation token?**
```
https://localhost:3000/account_activations/zU1rBOzKcQHuPqKvtC3YbQ/edit?email=felipe%40exemplo.com

The activation token is zU1rBOzKcQHuPqKvtC3YbQ
```

**2. Verify at the console that the User is authenticated according to the activation token in the URL from the previous exercise. Is the user now activated?**
```
> user = User.find(104)
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 104], ["LIMIT", 1]]
 => #<User id: 104, name: "felipe 1", email: "felipe@exemplo.com", created_at: "2018-05-27 17:26:00", updated_at: "2018-05-27 17:27:51", password_digest: "$2a$10$wLekbpTKgJ9Z88f3qyZiu.zaK1cFEEZ5E/eUvcJVdAC...", remember_digest: nil, admin: false, activation_digest: "$2a$10$R9PKeiA6QMAvDWy.8MiUOOID42qJPpNbP4T.2XwH.wr...", activated: true, activated_at: "2018-05-27 17:27:51">

activated: true, activated_at: "2018-05-27 17:27:51"
```

## 11.3.3 Activation test and refactoring

**1. In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.**
```
def activate
    update_columns(activated: true, activated_at: Time.zone.now)
end

$ rails test
Finished in 1.48594s
39 tests, 181 assertions, 0 failures, 0 errors, 0 skips
```

**2. Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)**
```
def index
    @users = User.where(activated: true).paginate(page: params[:page])
end

def show
    @user = User.find(params[:id])
    redirect_to root_url and return unless @user.activated
end
```

## 11.4 Email in production

**1. Sign up for a new account in production. Did you get the email?**
```
Yes, I received, took a while but received.
```

**2. Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.**
```
It works, the account is activated.

2018-05-27T18:07:46.742806+00:00 app[web.1]: D, [2018-05-27T18:07:46.741696 #6] DEBUG -- : [055ae635-dabc-4eea-bdb5-1439a3b07f13]   User Load (1.7ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = $1 LIMIT $2  [["email", "felipe.kosouski@gmail.com"], ["LIMIT", 1]]
2018-05-27T18:07:46.864035+00:00 heroku[router]: at=info method=GET path= "/account_activations/hI88MUlAN1ag-QrrtdfNzA/edit?email=felipe.kosouski%40gmail.com" host=murmuring-island-17028.herokuapp.com request_id=055ae635-dabc-4eea-bdb5-1439a3b07f13 fwd="191.179.227.94" dyno=web.1 connect=0ms service=319ms status=302 bytes=1041 protocol=https
2018-05-27T18:07:46.857387+00:00 app[web.1]: D, [2018-05-27T18:07:46.857242 #6] DEBUG -- : [055ae635-dabc-4eea-bdb5-1439a3b07f13]   SQL (3.2ms)  UPDATE "users" SET "activated" = 't', "activated_at" = '2018-05-27 18:07:46.851870' WHERE "users"."id" = $1  [["id", 101]]
```
