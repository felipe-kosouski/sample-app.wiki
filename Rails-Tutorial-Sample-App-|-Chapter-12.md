**Answers**

## 12.1.1 Password resets controller

**1. Verify that the test suite is still green.**
```
The tests are still green

$ rails test
Finished in 3.93586s
39 tests, 181 assertions, 0 failures, 0 errors, 0 skips
```
**2. Why does Table 12.1 list the _url form of the edit named route instead of the _path form? Hint: The answer is the same as for the similar account activations exercise (Section 11.1.1.1).**
```
Because it's going to need access to a resource outside the application domain.
```

## 12.1.2 New password resets

**1. Why does the form_for in Listing 12.4 use :password_reset instead of @password_reset?**
```
Because it doesn't need to reference an instance of and object.
```

# 12.1.3 Password reset create action

**1. Submit a valid email address to the form shown in Figure 12.6. What error message do you get?**
```
ArgumentError in PasswordResetsController#create
wrong number of arguments (given 1, expected 0)
```

**2. Confirm at the console that the user in the previous exercise has valid reset_digest and reset_sent_at attributes, despite the error. What are the attribute values?**
```
> user = User.find_by(email: "felipe@example.com")
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "felipe@example.com"], ["LIMIT", 1]]
 => #<User id: 102, name: "Felipe Kosouski", email: "felipe@example.com", created_at: "2018-05-27 14:24:24", updated_at: "2018-05-30 03:16:43", password_digest: "$2a$10$//YFznVVDRRKFT7RorJHUeamCAct0UuVhybnCtsCYFP...", remember_digest: nil, admin: false, activation_digest: "$2a$10$MzVKgPnp/lb0Vs/0R7sQmO9i3S3FM0yVBacp.0R7coW...", activated: false, activated_at: nil, reset_digest: "$2a$10$V0nHNa2Tzb917v3bWkzfneWf9NRCxD5M4XfEd.hFRF....", reset_sent_at: "2018-05-30 03:16:43">

reset_digest: "$2a$10$V0nHNa2Tzb917v3bWkzfneWf9NRCxD5M4XfEd.hFRF....", 
reset_sent_at: "2018-05-30 03:16:43"
```

## 12.2.1 Password reset mailer and templates

**1. Preview the email templates in your browser. What do the Date fields read for your previews?**
```
Date:
Wed, 30 May 2018 03:26:59 +0000
```

**2. Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?**
```
UserMailer#password_reset: processed outbound mail in 27.2ms
Sent mail to felipe@example.com (10.8ms)
Date: Wed, 30 May 2018 00:25:21 -0300
From: noreply@example.com
To: felipe@example.com
Message-ID: <5b0e19a1df038_11c33fcec297388c513f4@MacBook-Pro-de-Felipe.local.mail>
Subject: Password reset
Mime-Version: 1.0
Content-Type: multipart/alternative;
 boundary="--==_mimepart_5b0e19a1dde3a_11c33fcec297388c5128c";
 charset=UTF-8
Content-Transfer-Encoding: 7bit


----==_mimepart_5b0e19a1dde3a_11c33fcec297388c5128c
Content-Type: text/plain;
 charset=UTF-8
Content-Transfer-Encoding: 7bit

To reset your password click the link below:

https://localhost:3000/password_resets/mIP71GVEYz_8n_dRhKMxLQ/edit?email=felipe%40example.com

This link will expire in two hours.

If you did not request your password to be reset, please ignore this email and
your password will stay as it is.

----==_mimepart_5b0e19a1dde3a_11c33fcec297388c5128c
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
    <h1>Password reset</h1>

<p>To reset your password click the link below:</p>

<a href="https://localhost:3000/password_resets/mIP71GVEYz_8n_dRhKMxLQ/edit?email=felipe%40example.com">Reset password</a>

<p>This link will expire in two hours.</p>

<p>
  If you did not request your password to be reset, please ignore this email and
  your password will stay as it is.
</p>
  </body>
</html>

----==_mimepart_5b0e19a1dde3a_11c33fcec297388c5128c--
```

**3. At the console, find the user object corresponding to the email address from the previous exercise and verify that it has valid reset_digest and reset_sent_at attributes.**
```
> user = User.find_by(email: "felipe@example.com")
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "felipe@example.com"], ["LIMIT", 1]]
 => #<User id: 102, name: "Felipe Kosouski", email: "felipe@example.com", created_at: "2018-05-27 14:24:24", updated_at: "2018-05-30 03:25:21", password_digest: "$2a$10$//YFznVVDRRKFT7RorJHUeamCAct0UuVhybnCtsCYFP...", remember_digest: nil, admin: false, activation_digest: "$2a$10$MzVKgPnp/lb0Vs/0R7sQmO9i3S3FM0yVBacp.0R7coW...", activated: false, activated_at: nil, reset_digest: "$2a$10$TmwJy3wH6ftyJ716xeYXqO00bQLdGJymOXdfqooq6LX...", reset_sent_at: "2018-05-30 03:25:21">

reset_digest: "$2a$10$TmwJy3wH6ftyJ716xeYXqO00bQLdGJymOXdfqooq6LX...", 
reset_sent_at: "2018-05-30 03:25:21"
```

## 12.2.2 Email tests

**1. Run just the mailer tests. Are they green?**
```
Yes, they are green

$ rails test
Finished in 2.19624s
40 tests, 188 assertions, 0 failures, 0 errors, 0 skips
```

**2. Confirm that the test goes red if you remove the second call to CGI.escape in Listing 12.12.**
```
When removing the CGI.escape
>> assert_match user.email,  mail.body.encoded

The tests goes RED

$ rails test
Failure:
UserMailerTest#test_password_reset [/Users/felipekosouski/Workspace/Web5/sample-app/test/mailers/user_mailer_test.rb:25]:
Expected /michael@example\.com/ to match # encoding: US-ASCII
"\r\n----==_mimepart_5b0e1c6ff0775_14593fc98e83ee8c971b1\r\nContent-Type: text/plain;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\nTo reset your password click the link below:\r\n\r\nhttp://example.com/password_resets/6PhqRlOuVSamz7HadEjLgw/edit?email=michael%40example.com\r\n\r\nThis link will expire in two hours.\r\n\r\nIf you did not request your password to be reset, please ignore this email and\r\nyour password will stay as it is.\r\n\r\n----==_mimepart_5b0e1c6ff0775_14593fc98e83ee8c971b1\r\nContent-Type: text/html;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\n<!DOCTYPE html>\r\n<html>\r\n  <head>\r\n    <meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\" />\r\n    <style>\r\n      /* Email styles need to be inline */\r\n    </style>\r\n  </head>\r\n\r\n  <body>\r\n    <h1>Password reset</h1>\r\n\r\n<p>To reset your password click the link below:</p>\r\n\r\n<a href=\"http://example.com/password_resets/6PhqRlOuVSamz7HadEjLgw/edit?email=michael%40example.com\">Reset password</a>\r\n\r\n<p>This link will expire in two hours.</p>\r\n\r\n<p>\r\n  If you did not request your password to be reset, please ignore this email and\r\n  your password will stay as it is.\r\n</p>\r\n  </body>\r\n</html>\r\n\r\n----==_mimepart_5b0e1c6ff0775_14593fc98e83ee8c971b1--\r\n".
```

## 12.3.1 Reset edit action

**1. Follow the link in the email from the server log in Section 12.2.1.1. Does it properly render the form as shown in Figure 12.11?**
```
Yes, it renders the form
[See Screenshot](https://imgur.com/nLjf0mS)
```

**2. What happens if you submit the form from the previous exercise?**
```
It returns an error that says
Unknown action
The action 'update' could not be found for PasswordResetsController
```

## 12.3.2 Updating the reset

**1. Follow the email link from Section 12.2.1.1 again and submit mismatched passwords to the form. What is the error message?**
```
It gives a password mismatch error

[See Screenshot](https://imgur.com/CTal5oQ)
```

**2. In the console, find the user belonging to the email link, and retrieve the value of the password_digest attribute. Now submit valid matching passwords to the form shown in Figure 12.12. Did the submission appear to work? How did it affect the value of password_digest? Hint: Use user.reload to retrieve the new value.**
```
Before updating the password
> user.password_digest
 => "$2a$10$wLekbpTKgJ9Z88f3qyZiu.zaK1cFEEZ5E/eUvcJVdAClPvClsMQdS"

After updating the password
> user.password_digest
 => "$2a$10$NMvdFku1M.ydUHQxq.ZRMe3tv/Mr9BWcBk/bLfuWg5bBCOpN.MiW2"

The update worked.
```

## 12.3.3 Password reset test

**1. In Listing 12.6, the create_reset_digest method makes two calls to update_attribute, each of which requires a separate database operation. By filling in the template shown in Listing 12.20, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green. (For convenience, Listing 12.20 includes the results of solving the exercise in Listing 11.39.)**
```
After changing, the method looks like this
def create_reset_digest
    self.reset_token = User.new_token
    update_columns(reset_digest: User.digest(reset_token), reset_sent_at: Time.zone.now)
end
```


**2. Write an integration test for the expired password reset branch in Listing 12.16 by filling in the template shown in Listing 12.21. (This code introduces response.body, which returns the full HTML body of the page.) There are many ways to test for the result of an expiration, but the method suggested by Listing 12.21 is to (case-insensitively) check that the response body includes the word “expired”.**
```
Filling the space with
    assert_match (/expired/i), response.body
looks for a 'expired' word in the body of the page.

$ rails test
Finished in 2.02410s
42 tests, 209 assertions, 0 failures, 0 errors, 0 skips
```

**3. Expiring password resets after a couple of hours is a nice security precaution, but there is an even more secure solution for cases where a public computer is used. The reason is that the password reset link remains active for 2 hours and can be used even if logged out. If a user reset their password from a public machine, anyone could press the back button and change the password (and get logged in to the site). To fix this, add the code shown in Listing 12.22 to clear the reset digest on successful password update.5**
```
Code added to password_resets_controller.rb
```

**4. Add a line to Listing 12.18 to test for the clearing of the reset digest in the previous exercise. Hint: Combine assert_nil (first seen in Listing 9.25) with user.reload (Listing 11.33) to test the reset_digest attribute directly.**
```
added lines to listing 12.18

user.reload
assert_nil user.reset_digest

$ rails test
Finished in 2.23639s
42 tests, 210 assertions, 0 failures, 0 errors, 0 skips
```

## 12.4 Email in production (take two)

**1. Sign up for a new account in production. Did you get the email?**
```
Yes, I got the email
```

**2. Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.**
```
The activations is working normally

From: noreply@example.com
2018-05-30T05:12:00.600919+00:00 app[web.1]: To: felipe_zoboomafoo@hotmail.com
2018-05-30T05:12:00.600921+00:00 app[web.1]: Subject: Account activation
2018-05-30T05:12:00.600920+00:00 app[web.1]: Message-ID: <5b0e329fba7d3_a97728c664c6@128693ba-9e79-4880-b148-1dbb95842fad.mail>
2018-05-30T05:12:00.600923+00:00 app[web.1]: Mime-Version: 1.0
2018-05-30T05:12:00.600924+00:00 app[web.1]: Content-Type: multipart/alternative;
2018-05-30T05:12:00.600925+00:00 app[web.1]: boundary="--==_mimepart_5b0e329fb51e4_a97728c663c5";
2018-05-30T05:12:00.600927+00:00 app[web.1]: charset=UTF-8
2018-05-30T05:12:00.600930+00:00 app[web.1]:
2018-05-30T05:12:00.600928+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
2018-05-30T05:12:00.600929+00:00 app[web.1]:
2018-05-30T05:12:00.600932+00:00 app[web.1]: ----==_mimepart_5b0e329fb51e4_a97728c663c5
2018-05-30T05:12:00.600933+00:00 app[web.1]: Content-Type: text/plain;
2018-05-30T05:12:00.600934+00:00 app[web.1]: charset=UTF-8
2018-05-30T05:12:00.600935+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
2018-05-30T05:12:00.600936+00:00 app[web.1]:
2018-05-30T05:12:00.600937+00:00 app[web.1]: Hi Felipe Kosouski 2,
2018-05-30T05:12:00.600938+00:00 app[web.1]:
2018-05-30T05:12:00.600939+00:00 app[web.1]: Welcome to the Sample App! Click on the link below to activate your account:
2018-05-30T05:12:00.600940+00:00 app[web.1]:
2018-05-30T05:12:00.600942+00:00 app[web.1]: https://murmuring-island-17028.herokuapp.com/account_activations/MeAkRLJ9AoAeo0UuLC9zMw/edit?email=felipe_zoboomafoo%40hotmail.com
2018-05-30T05:12:00.600943+00:00 app[web.1]:
2018-05-30T05:12:00.600944+00:00 app[web.1]: ----==_mimepart_5b0e329fb51e4_a97728c663c5
2018-05-30T05:12:00.600945+00:00 app[web.1]: Content-Type: text/html;
2018-05-30T05:12:00.600946+00:00 app[web.1]: charset=UTF-8
2018-05-30T05:12:00.600947+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
2018-05-30T05:12:00.600948+00:00 app[web.1]:
2018-05-30T05:12:00.600949+00:00 app[web.1]: <!DOCTYPE html>
2018-05-30T05:12:00.600950+00:00 app[web.1]: <html>
2018-05-30T05:12:00.600951+00:00 app[web.1]: <head>
2018-05-30T05:12:00.600953+00:00 app[web.1]: <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
2018-05-30T05:12:00.600954+00:00 app[web.1]: <style>
2018-05-30T05:12:00.600955+00:00 app[web.1]: /* Email styles need to be inline */
2018-05-30T05:12:00.600956+00:00 app[web.1]: </style>
2018-05-30T05:12:00.600957+00:00 app[web.1]: </head>
2018-05-30T05:12:00.600958+00:00 app[web.1]:
2018-05-30T05:12:00.600959+00:00 app[web.1]: <body>
2018-05-30T05:12:00.600961+00:00 app[web.1]: <h1>Sample App</h1>
2018-05-30T05:12:00.600962+00:00 app[web.1]:
2018-05-30T05:12:00.600963+00:00 app[web.1]: <p>Hi Felipe Kosouski 2,</p>
2018-05-30T05:12:00.600964+00:00 app[web.1]:
2018-05-30T05:12:00.600965+00:00 app[web.1]: <p>
2018-05-30T05:12:00.600966+00:00 app[web.1]: Welcome to the Sample App! Click on the link below to activate your account:
2018-05-30T05:12:00.600967+00:00 app[web.1]: </p>
2018-05-30T05:12:00.600968+00:00 app[web.1]:
2018-05-30T05:12:00.600969+00:00 app[web.1]: <a href="https://murmuring-island-17028.herokuapp.com/account_activations/MeAkRLJ9AoAeo0UuLC9zMw/edit?email=felipe_zoboomafoo%40hotmail.com">Activate</a>
2018-05-30T05:12:00.600971+00:00 app[web.1]: </body>
2018-05-30T05:12:00.600972+00:00 app[web.1]: </html>
2018-05-30T05:12:00.600973+00:00 app[web.1]:
2018-05-30T05:12:00.600975+00:00 app[web.1]:
2018-05-30T05:12:00.600974+00:00 app[web.1]: ----==_mimepart_5b0e329fb51e4_a97728c663c5--
```


**3. Are you able to successfully update your password?**
```
Yes, I was able to reset my password
```
