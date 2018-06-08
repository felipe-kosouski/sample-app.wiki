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

**1. **