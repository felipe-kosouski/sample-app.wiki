**Answers**

## 14.1.1 A problem with the data model (and a solution)

**1. For the user with id equal to 1 from Figure 14.7, what would the value of user.following.map(&:id) be? (Recall the map(&:method_name) pattern from Section 4.3.2; user.following.map(&:id) just returns the array of ids.)**
```
It would get and array of all the users that the user with the passed id is following.
```


**2. By referring again to Figure 14.7, determine the ids of user.following for the user with id equal to 2. What would the value of user.following.map(&:id) be for this user?**
```
[1]
```

## 14.1.2 User/relationship associations

**1. Using the create method from Table 14.1 in the console, create an active relationship for the first user in the database where the followed id is the second user.**
```
> user.active_relationships.create(followed_id: User.find(2))
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
   (0.0ms)  SAVEPOINT active_record_1
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
 => #<Relationship id: nil, follower_id: 1, followed_id: nil, created_at: nil, updated_at: nil>
```

**2. Confirm that the values for active_relationship.followed and active_relationship.follower are correct.**
```
> active_relationship.followed
 => nil

> active_relationship.follower
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-06-09 15:24:13", updated_at: "2018-06-09 15:24:13", password_digest: "$2a$10$PQ3LUD1/ASvrxw73IB8mcOuLBh5uu9W9fTMpSmYtEqQ...", remember_digest: nil, admin: true, activation_digest: "$2a$10$J8DwZCT5qz1rodKLZ0BsL.hJaFzvIXjKbFfn5YuYeIo...", activated: true, activated_at: "2018-06-09 15:24:13", reset_digest: nil, reset_sent_at: nil>
```

## 14.1.3 Relationship validations

**1. Verify by commenting out the validations in Listing 14.5 that the tests still pass. (This is a change as of Rails 5, and in previous versions of Rails the validations are required. We’ll plan to leave them in for completeness, but it’s worth bearing in mind that you may see these validations omitted in other people’s code.)**
```
class Relationship < ApplicationRecord
  belongs_to :follower, class_name: "User"
  belongs_to :followed, class_name: "User"
  #validates :follower_id, presence: true
  #validates :followed_id, presence: true
end

$ rails test
Finished in 2.21307s
57 tests, 306 assertions, 0 failures, 0 errors, 0 skips
```

## 14.1.4 Followed users

**1. At the console, replicate the steps shown in Listing 14.9.**
```
> user1.following?(user2)
  User Exists (5.4ms)  SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]
 => false

> user1.follow(user2)
   (0.1ms)  SAVEPOINT active_record_1
  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  SQL (7.1ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 1], ["followed_id", 2], ["created_at", "2018-06-14 14:28:04.929149"], ["updated_at", "2018-06-14 14:28:04.929149"]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
  User Load (0.3ms)  SELECT  "users".* FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? LIMIT ?  [["follower_id", 1], ["LIMIT", 11]]
 => #<ActiveRecord::Associations::CollectionProxy [#<User id: 2, name: "Ebba Mante", email: "example-1@railstutorial.org", created_at: "2018-06-09 15:24:13", updated_at: "2018-06-09 15:24:13", password_digest: "$2a$10$Mkobi1FIOyNuILgPu9nGquCZ2LzqfYaHyrbC7msdL7R...", remember_digest: nil, admin: false, activation_digest: "$2a$10$CuUxx8u9HVQl5raQuGH2lOhhLvNhrPKV95VYhfrBCuP...", activated: true, activated_at: "2018-06-09 15:24:13", reset_digest: nil, reset_sent_at: nil>]>

> user1.following?(user2)
  User Exists (0.1ms)  SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]
 => true

> user1.unfollow(user2)
   (0.1ms)  SAVEPOINT active_record_1
  SQL (0.2ms)  DELETE FROM "relationships" WHERE "relationships"."follower_id" = ? AND "relationships"."followed_id" = 2  [["follower_id", 1]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
 => [#<User id: 2, name: "Ebba Mante", email: "example-1@railstutorial.org", created_at: "2018-06-09 15:24:13", updated_at: "2018-06-09 15:24:13", password_digest: "$2a$10$Mkobi1FIOyNuILgPu9nGquCZ2LzqfYaHyrbC7msdL7R...", remember_digest: nil, admin: false, activation_digest: "$2a$10$CuUxx8u9HVQl5raQuGH2lOhhLvNhrPKV95VYhfrBCuP...", activated: true, activated_at: "2018-06-09 15:24:13", reset_digest: nil, reset_sent_at: nil>]

> user1.following?(user2)
  User Exists (0.2ms)  SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]
 => false
```

**2. What is the SQL for each of the commands in the previous exercise?**
```
1. SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]

2. SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]SQL (7.1ms)  
INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 1], ["followed_id", 2], ["created_at", "2018-06-14 14:28:04.929149"], ["updated_at", "2018-06-14 14:28:04.929149"]]

3. SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]

4. DELETE FROM "relationships" WHERE "relationships"."follower_id" = ? AND "relationships"."followed_id" = 2  [["follower_id", 1]]

5. SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 1], ["id", 2], ["LIMIT", 1]]
```

## 14.1.5 Followers

**1. At the console, create several followers for the first user in the database (which you should call user). What is the value of user.followers.map(&:id)?**
```
> user.followers.map(&:id)
  User Load (0.2ms)  SELECT "users".* FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]
 => [2, 3, 4, 5, 6, 7]
```

**2. Confirm that user.followers.count matches the number of followers you created in the previous exercise.**
```
 user.followers.count
   (0.2ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]
 => 6

It matches the number of users.
```

**3. What is the SQL used by user.followers.count? How is this different from user.followers.to_a.count? Hint: Suppose that the user had a million followers.**
```
SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]

user.followers.count runs the count directly in the database, and user.followers.to_a.count runs the count in the array, so if we had a million followers, user.followers.to_a.count would be better, because it wouldn't affect the database performance.
```

## 14.2.1 Sample following data

**1. Using the console, confirm that User.first.followers.count matches the value expected from Listing 14.14.**
```
User.first.followers.count
  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
   (0.3ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]
 => 38
```

**2. Confirm that User.first.following.count is correct as well.**
```
> User.first.following.count
  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
   (0.2ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ?  [["follower_id", 1]]
 => 49
```

## 14.2.2 Stats and a follow form

**1. Verify that /users/2 has a follow form and that /users/5 has an unfollow form. Is there a follow form on /users/1?**

[/users/2 with follow form](https://imgur.com/IUHxmdJ)

[/users/5 with unfollow form](https://imgur.com/DECjAqt)

[/users/1 without any form](https://imgur.com/JVzAGgk)

`The /users/1 page doesn't have any form because it's the current user, he can't follow or unfollow himself`

**2. Confirm in the browser that the stats appear correctly on the Home page and on the profile page.**

[Home page with stats](https://imgur.com/kexhQ2l)

[Profile page with stats](https://imgur.com/FEFgthW)

`It's confirmed`

**3. Write tests for the stats on the Home page. Hint: Add to the test in Listing 13.28. Why don’t we also have to test the stats on the profile page?**
```
assert_match @user.followers.count.to_s, response.body
assert_match @user.following.count.to_s, response.body

$ rails test
Finished in 6.10902s
58 tests, 314 assertions, 0 failures, 0 errors, 0 skips

Because it uses the same partial
```

## 14.2.3 Following and followers pages

**1. Verify in a browser that /users/1/followers and /users/1/following work. Do the image links in the sidebar work as well?**

`It's working`

[/users/1/followers page](https://imgur.com/OOsAOjK)

[/users/1/following page](https://imgur.com/TFhgqkw)

**2. Comment out the application code needed to turn the assert_select tests in Listing 14.29 red to confirm they’re testing the right thing.**
```
```

## 14.2.4 A working follow button the standard way

**1. Follow and unfollow /users/2 through the web. Did it work?**
```
Yes, it worked.
```

**2. According to the server log, which templates are rendered in each case?**
```
Rendering users/show.html.erb within layouts/application
Rendered users/_follow.html.erb (1.9ms)
Rendered users/_follow_form.html.erb (6.5ms)
Rendered users/show.html.erb within layouts/application (18.0ms)
Rendered layouts/_rails_default.html.erb (29.8ms)
Rendered layouts/_shim.html.erb (0.3ms)
Rendered layouts/_header.html.erb (2.5ms)
Rendered layouts/_footer.html.erb (0.5ms)

All these templates are rendered in both cases
```

## 14.2.5 A working follow button with Ajax

**1. Unfollow and refollow /users/2 through the web. Did it work?**
```
Yes, it worked.
```

**2. According to the server log, which templates are rendered in each case?**
```
When we unfollow a user, the template users/_follow.html.erb is rendered. and when we follow a user, the template users/_unfollow.html.erb is rendered.
```

## 14.2.6 Following tests

**1. By commenting and uncommenting each of the lines in the respond_to blocks (Listing 14.36), verify that the tests are testing the right things. Which test fails in each case?**
```
When commenting the line
   format.html { redirect_to @user }

The test_should_follow_a_user_the_standard_way fails

And when commenting the line
   format.js

The test_should_follow_a_user_with_Ajax fails
```

**2. What happens if you delete one of the occurrences of xhr: true in Listing 14.40? Explain why this is a problem, and why the procedure in the previous exercise would catch it.**
```
The tests are still green, because it goes for either html or js. The procedure in the previous exercise would catch it because we define what we need.
```

## 14.3.1 Motivation and strategy

**1. Assuming the micropost’s ids are numbered sequentially, with larger numbers being more recent, what would user.feed.map(&:id) return for the feed shown in Figure 14.22? Hint: Recall the default scope from Section 13.1.4.**
```
[10, 9, 7, 5, 4, 2, 1]
```

## 14.3.2 A first feed implementation

**1. In Listing 14.44, remove the part of the query that finds the user’s own posts. Which test in Listing 14.42 breaks?**
```
Micropost.where("user_id IN (?)", id)

# Posts from self
    michael.microposts.each do |post_self|
      assert michael.feed.include?(post_self)
    end
```

**2. In Listing 14.44, remove the part of the query that finds the followed users’ posts. Which test in Listing 14.42 breaks?**
```
Micropost.where("user_id = ?", following_ids)

# Posts from followed user
    lana.microposts.each do |post_following|
      assert michael.feed.include?(post_following)
    end
```

**3. How could you change the query in Listing 14.44 to have the feed erroneously return microposts of unfollowed users, thereby breaking the third test in Listing 14.42? Hint: Returning all the microposts would do the trick.**
```
Micropost.all

# Posts from unfollowed user
    archer.microposts.each do |post_unfollowed|
      assert_not michael.feed.include?(post_unfollowed)
    end
```

## 14.3.3 Subselects

**1. Write an integration test to verify that the first page of the feed appears on the Home page as required. A template appears in Listing 14.49.**

**2. Note that Listing 14.49 escapes the expected HTML using CGI.escapeHTML (which is closely related to the CGI.escape method we used in Section 11.2.3 to escape URLs). Why is escaping the HTML necessary in this case? Hint: Try removing the escaping and carefully inspect the page source for the micropost content that doesn’t match. Using the search feature of your terminal shell (Cmd-F on Ctrl-F on most systems) to find the word “sorry” may prove particularly helpful.**




