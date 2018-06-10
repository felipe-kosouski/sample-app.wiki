**Answers**

## 13.1 A Micropost model

**1. Using Micropost.new in the console, instantiate a new Micropost object called micropost with content “Lorem ipsum” and user id equal to the id of the first user in the database. What are the values of the magic columns created_at and updated_at?**
```
> micropost = Micropost.new(content: "Lorem ipsum", user_id: 1)
 => #<Micropost id: nil, content: "Lorem ipsum", user_id: 1, created_at: nil, updated_at: nil>

The values are nil
created_at: nil, updated_at: nil
```

**2. What is micropost.user for the micropost in the previous exercise? What about micropost.user.name?**
```
> micropost.user
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-05-14 03:40:56", updated_at: "2018-05-14 03:40:56", password_digest: "$2a$10$JqSvRrsC13NLRIzS3F86CuaYSeZI289HSgsnz4jYtmg...", remember_digest: nil, admin: true, activation_digest: nil, activated: false, activated_at: nil, reset_digest: nil, reset_sent_at: nil>

> micropost.user.name
 => "Example User"
```

*3. Save the micropost to the database. What are the values of the magic columns now?**
```
> micropost.save
   (0.1ms)  begin transaction
  SQL (0.6ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2018-06-08 19:14:31.554476"], ["updated_at", "2018-06-08 19:14:31.554476"]]
   (6.8ms)  commit transaction
 => true

The values for created and updated_at are
["created_at", "2018-06-08 19:14:31.554476"], ["updated_at", "2018-06-08 19:14:31.554476"]]
```

## 13.1.2 Micropost validations

**1. At the console, instantiate a micropost with no user id and blank content. Is it valid? What are the full error messages?**
```
No, it's not valid.

> micropost = Micropost.new
 => #<Micropost id: nil, content: nil, user_id: nil, created_at: nil, updated_at: nil>
2.5.0 :006 > micropost.save
   (0.1ms)  begin transaction
   (0.0ms)  rollback transaction
 => false
2.5.0 :007 > micropost.errors.full_messages
 => ["User must exist", "User can't be blank", "Content can't be blank"]
```

**2. At the console, instantiate a second micropost with no user id and content that’s too long. Is it valid? What are the full error messages?**
```
No, it's not valid

> micropost_2 = Micropost.new(content: "a" * 150)
 => #<Micropost id: nil, content: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...", user_id: nil, created_at: nil, updated_at: nil>
2.5.0 :009 > micropost_2.save
   (0.1ms)  begin transaction
   (0.0ms)  rollback transaction
 => false
2.5.0 :010 > micropost_2.errors.full_messages
 => ["User must exist", "User can't be blank", "Content is too long (maximum is 140 characters)"]
```

## 13.1.3 User/Micropost associations

**1. Set user to the first user in the database. What happens when you execute the command micropost = user.microposts.create(content: "Lorem ipsum")?**
```
When we execute the command, a micropost for the first user is created.

> user = User.first
  User Load (0.1ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-05-14 03:40:56", updated_at: "2018-05-14 03:40:56", password_digest: "$2a$10$JqSvRrsC13NLRIzS3F86CuaYSeZI289HSgsnz4jYtmg...", remember_digest: nil, admin: true, activation_digest: nil, activated: false, activated_at: nil, reset_digest: nil, reset_sent_at: nil>
2.5.0 :002 > micropost = user.microposts.create(content: "Lorem ipsum")
   (0.1ms)  begin transaction
  SQL (0.5ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2018-06-08 23:04:35.017363"], ["updated_at", "2018-06-08 23:04:35.017363"]]
   (2.1ms)  commit transaction
 => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2018-06-08 23:04:35", updated_at: "2018-06-08 23:04:35">
```

**2. The previous exercise should have created a micropost in the database. Confirm this by running user.microposts.find(micropost.id). What if you write micropost instead of micropost.id?**
```
Confirmed
> user.microposts.find(micropost.id)
  Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND "microposts"."id" = ? LIMIT ?  [["user_id", 1], ["id", 2], ["LIMIT", 1]]
 => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2018-06-08 23:04:35", updated_at: "2018-06-08 23:04:35">

If we write just micropost instead of micropost.id, we'll get an error saying that we need to pass an id instead of a instance of active record.

> user.microposts.find(micropost)
Traceback (most recent call last):
        1: from (irb):4
ArgumentError (You are passing an instance of ActiveRecord::Base to `find`. Please pass the id of the object by calling `.id`.)
```

**3. What is the value of user == micropost.user? How about user.microposts.first == micropost?**
```
> user == micropost.user
 => true

> user.microposts.first == micropost
  Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."id" ASC LIMIT ?  [["user_id", 1], ["LIMIT", 1]]
 => false
```

## 13.1.4 Micropost refinements

**1. How does the value of Micropost.first.created_at compare to Micropost.last.created_at?**
```
They are different. The first is always getting the most recent.

> Micropost.last.created_at
  Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" ASC LIMIT ?  [["LIMIT", 1]]
 => Fri, 08 Jun 2018 19:14:31 UTC +00:00

2.5.0 :003 > Micropost.first.created_at
  Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" DESC LIMIT ?  [["LIMIT", 1]]
 => Fri, 08 Jun 2018 23:04:35 UTC +00:00
```

**2. What are the SQL queries for Micropost.first and Micropost.last? Hint: They are printed out by the console.**
```
> Micropost.first
  Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" DESC LIMIT ?  [["LIMIT", 1]]

Micropost.last
  Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" ASC LIMIT ?  [["LIMIT", 1]]
```

**3. Let user be the first user in the database. What is the id of its first micropost? Destroy the first user in the database using the destroy method, then confirm using Micropost.find that the user’s first micropost was also destroyed.**
```
It's first micropost have the id = 2

> user.microposts.first
  Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["LIMIT", 1]]
 => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2018-06-08 23:04:35", updated_at: "2018-06-08 23:04:35">

> user.destroy
   (0.1ms)  begin transaction
  Micropost Load (0.2ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC  [["user_id", 1]]
  SQL (0.5ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 2]]
  SQL (0.1ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 1]]
  SQL (0.2ms)  DELETE FROM "users" WHERE "users"."id" = ?  [["id", 1]]
   (6.6ms)  commit transaction
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-05-14 03:40:56", updated_at: "2018-05-14 03:40:56", password_digest: "$2a$10$JqSvRrsC13NLRIzS3F86CuaYSeZI289HSgsnz4jYtmg...", remember_digest: nil, admin: true, activation_digest: nil, activated: false, activated_at: nil, reset_digest: nil, reset_sent_at: nil>

2.5.0 :010 > Micropost.find(2)
  Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["id", 2], ["LIMIT", 1]]
Traceback (most recent call last):
        1: from (irb):10
ActiveRecord::RecordNotFound (Couldn't find Micropost with 'id'=2)

The micropost was deleted with the user
```

## 13.2.1 Rendering microposts

**1. As mentioned briefly in Section 7.3.3, helper methods like time_ago_in_words are available in the Rails console via the helper object. Using helper, apply time_ago_in_words to 3.weeks.ago and 6.months.ago.**
```
> helper.time_ago_in_words(3.weeks.ago)
 => "21 days"

> helper.time_ago_in_words(6.months.ago)
 => "6 months"
```

**2. What is the result of helper.time_ago_in_words(1.year.ago)?**
```
> helper.time_ago_in_words(1.year.ago)
 => "about 1 year"
```

**3. What is the Ruby class for a page of microposts? Hint: Use the code in Listing 13.23 as your model, and call the class method on paginate with the argument page: nil.**
```
It's an ActiveRecord_AssociationRelation

> user.microposts.paginate(page: nil).class
 => Micropost::ActiveRecord_AssociationRelation
```

## 13.2.2 Sample microposts

**1. See if you can guess the result of running (1..10).to_a.take(6). Check at the console to see if your guess is right.**
```
It'll take the first 6 numbers out of 10

> (1..10).to_a.take(6)
 => [1, 2, 3, 4, 5, 6]
```

**2. Is the to_a method in the previous exercise necessary?**
```
No, it isn't necessary, the result is the same as in the other exercise

> (1..10).take(6)
 => [1, 2, 3, 4, 5, 6]
```

**3. Faker has a huge number of occasionally amusing applications. By consulting the Faker documentation, learn how to print out a fake university name, a fake phone number, a fake Hipster Ipsum sentence, and a fake Chuck Norris fact.**
```
Fake University name
> Faker::University.name

Fake phone number
> Faker::PhoneNumber.phone_number

Fake hipster ipsum
> Faker::Hipster.sentence

Fake Chuck Norris Fact
> Faker::ChuckNorris.fact
```

## 13.2.3 Profile micropost tests

**1. Comment out the application code needed to change the two ’h1’ lines in Listing 13.28 from green to red.**
```
<section class="user_info">
      <h1>
        <%#= gravatar_for @user %>
        <%#= @user.name %>
      </h1>
</section>

UsersProfileTest#test_profile_display [/Users/felipekosouski/Workspace/Web5/sampleapp/test/integration/users_profile_test.rb:14]:
<Michael Example> expected but was
<>..
Expected 0 to be >= 1.
```

**2. Update Listing 13.28 to test that will_paginate appears only once. Hint: Refer to Table 5.2.**
```
assert_select 'div.pagination', count: 1
```

## 13.3.1 Micropost access control

**1. Why is it a bad idea to leave a copy of logged_in_user in the Users controller?**
```
Because of the DRY principle in Rails, the repetition of code is a bad practice.
```

## 13.3.2 Creating microposts

**1. Refactor the Home page to use separate partials for the two branches of the if-else statement.**
```
Created the partials _microposts.html.erb and _welcome.html.erb, and refactored the home page like below.

<% if logged_in? %>
  <%= render 'microposts' %>
<% else %>
  <%= render 'welcome' %>
<% end %>
```

## 13.3.3 A proto-feed

**1. Use the newly created micropost UI to create the first real micropost. What are the contents of the INSERT command in the server log?**
```
Started POST "/microposts" for 127.0.0.1 at 2018-06-10 18:23:53 -0300
Processing by MicropostsController#create as HTML
  Parameters: {"utf8"=>"✓", "authenticity_token"=>"gJ+xp+kkPRRipQD172mp//XNb5DTW0ilhDwfeQ19sMjcdYCTgJqtpt24HTKqrUfuQyYmZ5hrvH+fIoQWh5tdfg==", "micropost"=>{"content"=>"ta funcionando"}, "commit"=>"Post"}
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
   (0.0ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "ta funcionando"], ["user_id", 1], ["created_at", "2018-06-10 21:23:53.104227"], ["updated_at", "2018-06-10 21:23:53.104227"]]
   (6.3ms)  commit transaction
Redirected to http://0.0.0.0:3000/
Completed 302 Found in 11ms (ActiveRecord: 6.9ms)

Only the INSERT command
INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "ta funcionando"], ["user_id", 1], ["created_at", "2018-06-10 21:23:53.104227"], ["updated_at", "2018-06-10 21:23:53.104227"]]
```

**2. In the console, set user to the first user in the database. Confirm that the values of by Micropost.where("user_id = ?", user.id), user.microposts, and user.feed are all the same. Hint: It’s probably easiest to compare directly using ==.**
```
> Micropost.where("user_id = ?", user.id) == user.microposts
  Micropost Load (0.5ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC  [["user_id", 1]]
  Micropost Load (0.3ms)  SELECT "microposts".* FROM "microposts" WHERE (user_id = 1) ORDER BY "microposts"."created_at" DESC
 => true

> Micropost.where("user_id = ?", user.id) == user.feed
 => true
```

## 13.3.4 Destroying microposts

**1. **