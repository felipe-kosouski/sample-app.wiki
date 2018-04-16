**Answers**

## 6.1.1 Database migrations

**1. Rails uses a file called schema.rb in the db/ directory to keep track of the structure of the database (called the schema, hence the filename). Examine your local copy of db/schema.rb and compare its contents to the migration code in Listing 6.2.**
```
>> migration create_users.rb
class CreateUsers < ActiveRecord::Migration[5.1]
  def change
    create_table :users do |t|
      t.string :name
      t.string :email

      t.timestamps
    end
  end
end

>> schema.rb
ActiveRecord::Schema.define(version: 20180405193606) do

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "email"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end
end

```

**2. Most migrations (including all the ones in this tutorial) are reversible, which means we can “migrate down” and undo them with a single command, called db:rollback:
```$ rails db:rollback```
After running this command, examine db/schema.rb to confirm that the rollback was successful. (See Box 3.1 for another technique useful for reversing migrations.) Under the hood, this command executes the drop_table command to remove the users table from the database. The reason this works is that the change method knows that drop_table is the inverse of create_table, which means that the rollback migration can be easily inferred. In the case of an irreversible migration, such as one to remove a database column, it is necessary to define separate up and down methods in place of the single change method. Read about migrations in the Rails Guides for more information.**
```
$ rails db:rollback
>> schema.rb
ActiveRecord::Schema.define(version: 0) do

end
```

**3. Re-run the migration by executing rails db:migrate again. Confirm that the contents of db/schema.rb have been restored.**
```
$ rails db:migrate
>> schema.rb
ActiveRecord::Schema.define(version: 20180405193606) do

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "email"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end
end
```

## 6.1.2 The model file

**1. In a Rails console, use the technique from Section 4.4.4 to confirm that User.new is of class User and inherits from ApplicationRecord.**
```
> user1 = User.new
 => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil> 

> user1.class
 => User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime) 

> user1.class.superclass
 => ApplicationRecord(abstract)
```

**2. Confirm that ApplicationRecord inherits from ActiveRecord::Base.**
```
> user1.class.superclass.superclass
 => ActiveRecord::Base 
```

## 6.1.3 Creating user objects

**1. Confirm that user.name and user.email are of class String.**
```
> user.name.class
 => String 
> user.email.class
 => String 
```

**2. Of what class are the created_at and updated_at attributes?**
```
> user.created_at.class
 => ActiveSupport::TimeWithZone 
> user.updated_at.class
 => ActiveSupport::TimeWithZone 
```

## 6.1.4 Finding user objects

**1. Find the user by name. Confirm that find_by_name works as well. (You will often encounter this older style of find_by in legacy Rails applications.)**
```
> User.find_by(name: "A Nother")
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "A Nother"], ["LIMIT", 1]]
 => #<User id: 2, name: "A Nother", email: "another@example.org", created_at: "2018-04-09 14:52:34", updated_at: "2018-04-09 14:52:34"> 

> User.find_by_name("A Nother")
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "A Nother"], ["LIMIT", 1]]
 => #<User id: 2, name: "A Nother", email: "another@example.org", created_at: "2018-04-09 14:52:34", updated_at: "2018-04-09 14:52:34"> 
```

**2. For most practical purposes, User.all acts like an array, but confirm that in fact it’s of class User::ActiveRecord_Relation.**
```
> User.all.class
 => User::ActiveRecord_Relation
```

**3. Confirm that you can find the length of User.all by passing it the length method (Section 4.2.3). Ruby’s ability to manipulate objects based on how they act rather than on their formal class type is called duck typing, based on the aphorism that “If it looks like a duck, and it quacks like a duck, it’s probably a duck.”**
```
> User.all.length
  User Load (0.5ms)  SELECT "users".* FROM "users"
 => 2 
```

## 6.1.5 Updating user objects

**1. Update the user’s name using assignment and a call to save.**
```
> user.name = "Felipe Kosouski"
 => "Felipe Kosouski" 

user.save
   (0.2ms)  SAVEPOINT active_record_1
  SQL (0.3ms)  UPDATE "users" SET "name" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["name", "Felipe Kosouski"], ["updated_at", "2018-04-09 18:56:21.625279"], ["id", 1]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
 => true 

```

**2. Update the user’s email address using a call to update_attributes.**
```
> user.update_attributes(email: "felipe.kosouski@gmail.com")
   (0.2ms)  SAVEPOINT active_record_1
  SQL (0.3ms)  UPDATE "users" SET "email" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["email", "felipe.kosouski@gmail.com"], ["updated_at", "2018-04-09 18:58:23.207450"], ["id", 1]]
   (0.2ms)  RELEASE SAVEPOINT active_record_1
 => true 
```

**3. Confirm that you can change the magic columns directly by updating the created_at column using assignment and a save. Use the value 1.year.ago, which is a Rails way to create a timestamp one year before the present time.**
```
> user.update_attributes(created_at: 1.year.ago)
   (0.2ms)  SAVEPOINT active_record_1
  SQL (0.4ms)  UPDATE "users" SET "created_at" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["created_at", "2017-04-09 18:59:29.845520"], ["updated_at", "2018-04-09 18:59:29.847502"], ["id", 1]]
   (0.2ms)  RELEASE SAVEPOINT active_record_1
 => true 
```

## 6.2.1 A validity test

**1. In the console, confirm that a new user is currently valid.**
```
> user = User.new
 => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil> 
user.valid?
 => true 
```

**2. Confirm that the user created in Section 6.1.3 is also valid.**
```
> user = User.new(name: "Felipe Kosouski", email: "felipe.kosouski@gmail.com")
 => #<User id: nil, name: "Felipe Kosouski", email: "felipe.kosouski@gmail.com", created_at: nil, updated_at: nil> 
> user.valid?
 => true 
```

## 6.2.2 Validating presence

**1. Make a new user called u and confirm that it’s initially invalid. What are the full error messages?**
```
> u = User.new
 => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil> 
> u.valid?
 => false 
> u.errors.full_messages
 => ["Name can't be blank", "Email can't be blank"] 
```

**2. Confirm that u.errors.messages is a hash of errors. How would you access just the email errors?**
```
> u.errors.messages.class
 => Hash 

 > u.errors[:email]
 => ["can't be blank"] 
```

## 6.2.3 Length validation

**1. Make a new user with too-long name and email and confirm that it’s not valid.**
```
> user = User.new(name: "a" * 51, email: "a" * 244 + "@example.com")
 => #<User id: nil, name: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...", email: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...", created_at: nil, updated_at: nil> 
> user.valid?
 => false 
```

**2. What are the error messages generated by the length validation?**
```
> user.errors.full_messages
 => ["Name is too long (maximum is 50 characters)", "Email is too long (maximum is 255 characters)"]
```

## 6.2.4 Format validation

**1. By pasting in the valid addresses from Listing 6.18 and invalid addresses from Listing 6.19 into the test string area at Rubular, confirm that the regex from Listing 6.21 matches all of the valid addresses and none of the invalid ones.**
[See screenshot](https://imgur.com/piW454a)

**2. As noted above, the email regex in Listing 6.21 allows invalid email addresses with consecutive dots in the domain name, i.e., addresses of the form foo@bar..com. Add this address to the list of invalid addresses in Listing 6.19 to get a failing test, and then use the more complicated regex shown in Listing 6.23 to get the test to pass.**
```
>> invalid_addresses = %w[user@example,com user_at_foo.org user.name@example.
                           foo@bar_baz.com foo@bar+baz.com foo@bar..com]

Failure:
UserTest#test_email_validation_should_reject_invalid_addresses [/home/felipe/Documentos/Web5/sample_app/test/models/user_test.rb:47]:
"foo@bar..com" should be invalid

VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-]+(\.[a-z\d\-]+)*\.[a-z]+\z/i

rails test

Finished in 1.31202s
14 tests, 34 assertions, 0 failures, 0 errors, 0 skips
```

**3. Add foo@bar..com to the list of addresses at Rubular, and confirm that the regex shown in Listing 6.23 matches all the valid addresses and none of the invalid ones.**
[See Screenshot](https://imgur.com/NW6VSsh)

## 6.2.5 Uniqueness validation

**1. Add a test for the email downcasing from Listing 6.32, as shown in Listing 6.33. This test uses the reload method for reloading a value from the database and the assert_equal method for testing equality. To verify that Listing 6.33 tests the right thing, comment out the before_save line to get to red, then uncomment it to get to green.**
```
test "email addresses should be saved as lower-case" do
    mixed_case_email = "Foo@ExAMPle.CoM"
    @user.email = mixed_case_email
    @user.save
    assert_equal mixed_case_email.downcase, @user.reload.email
  end

#before_save { self.email = email.downcase }
> rails test
Failure:
UserTest#test_email_adresses_should_be_saved_as_lower-case [/home/felipe/Documentos/Web5/sample_app/test/models/user_test.rb:62]:
Expected: "foo@example.com"
  Actual: "Foo@ExAMPle.CoM"

before_save { self.email = email.downcase }
> rails test

Finished in 0.66482s
16 tests, 36 assertions, 0 failures, 0 errors, 0 skips

```

**2. By running the test suite, verify that the before_save callback can be written using the “bang” method email.downcase! to modify the email attribute directly, as shown in Listing 6.34.**
```
before_save { email.downcase! }

> rails test
Finished in 0.71629s
16 tests, 36 assertions, 0 failures, 0 errors, 0 skips
```

## 6.3.2 User has secure password

**1. Confirm that a user with valid name and email still isn’t valid overall.**
```
> user = User.new(name: "Felipe Kosouski", email: "felipe@email.com")
 => #<User id: nil, name: "Felipe Kosouski", email: "felipe@email.com", created_at: nil, updated_at: nil, password_digest: nil> 
> user.valid?
  User Exists (0.3ms)  SELECT  1 AS one FROM "users" WHERE LOWER("users"."email") = LOWER(?) LIMIT ?  [["email", "felipe@email.com"], ["LIMIT", 1]]
 => false 

```

**2. What are the error messages for a user with no password?**
```
> user.errors.full_messages
 => ["Password can't be blank"] 
```

## 6.3.3 Minimum password standards

**1. Confirm that a user with valid name and email but a too-short password isn’t valid.**
```
> user = User.new(name: "Felipe Kosouski", email: "email@example.com", password: "a" * 5, password_confirmation: "a" * 5)
 => #<User id: nil, name: "Felipe Kosouski", email: "email@example.com", created_at: nil, updated_at: nil, password_digest: "$2a$10$vlCiD3Fa6aCrgcczSaILdue5snf8piy5NQgVQeuCS6x..."> 
> user.valid?
  User Exists (0.3ms)  SELECT  1 AS one FROM "users" WHERE LOWER("users"."email") = LOWER(?) LIMIT ?  [["email", "email@example.com"], ["LIMIT", 1]]
 => false 
```

**2. What are the associated error messages?**
```
> user.errors.full_messages
 => ["Password is too short (minimum is 6 characters)"] 
```

## 6.3.4 Creating and authenticating a user

**1. Quit and restart the console, and then find the user created in this section.**
```
> exit

> rails c

> user = User.find_by(email: "felipe.kosouski@gmail.com")
  User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "felipe.kosouski@gmail.com"], ["LIMIT", 1]]
 => #<User id: 1, name: "Felipe Kosouski", email: "felipe.kosouski@gmail.com", created_at: "2018-04-15 23:23:41", updated_at: "2018-04-15 23:23:41", password_digest: "$2a$10$ewSGHoM4Js/XLbu.9mDKQOItzL/UV6geLy05PRd/BfZ..."> 
```

**2. Try changing the name by assigning a new name and calling save. Why didn’t it work?**
```
> user.name = "New name"
 => "New name" 
2.5.0 :004 > user.save
   (0.2ms)  begin transaction
  User Exists (0.5ms)  SELECT  1 AS one FROM "users" WHERE LOWER("users"."email") = LOWER(?) AND ("users"."id" != ?) LIMIT ?  [["email", "felipe.kosouski@gmail.com"], ["id", 1], ["LIMIT", 1]]
   (0.1ms)  rollback transaction
 => false 

> user.errors.full_messages
 => ["Password can't be blank", "Password is too short (minimum is 6 characters)"]
```

**3. Update user’s name to use your name. Hint: The necessary technique is covered in Section 6.1.5.**
```
> user.update_attribute(:name, "John John")
   (0.2ms)  begin transaction
  SQL (0.7ms)  UPDATE "users" SET "name" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["name", "John John"], ["updated_at", "2018-04-16 01:39:19.415322"], ["id", 1]]
   (65.0ms)  commit transaction
 => true 

> user.name
 => "John John" 
```