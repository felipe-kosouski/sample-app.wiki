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


