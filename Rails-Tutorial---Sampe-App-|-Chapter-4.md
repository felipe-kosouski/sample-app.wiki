**Answers**

## 4.2.2 Strings

**1. Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)**
```
$ 2.5.0 :009 > city = "Guarapuava"
 => "Guarapuava" 

$ 2.5.0 :010 > state = "Paraná"
 => "Paraná" 
```

**2. Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and a space, as in “Los Angeles, CA”.**
```
$ 2.5.0 :012 > puts "I live in #{city}, #{state}"
I live in Guarapuava, Paraná
 => nil 
```

**3. Repeat the previous exercise but with the city and state separated by a tab character.**
```
$ 2.5.0 :014 > puts "I live in #{city}\t#{state}"
I live in Guarapuava	Paraná
 => nil 
```

**4. What is the result if you replace double quotes with single quotes in the previous exercise?**
```
$ 2.5.0 :015 > puts 'I live in #{city}\t#{state}'
I live in #{city}\t#{state}
 => nil 
```

## 4.2.3 Objects and message passing

**1. What is the length of the string “racecar”?**
```
$ 2.5.0 :004 > "racecar".length
 => 7  (seven characters)
```

**2. Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed.**
```
$ 2.5.0 :005 > "racecar".reverse
 => "racecar" 
```

**3. Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal.**
```
$ 2.5.0 :007 > puts "Are equal" if s == s.reverse
Are equal
 => nil
```

**4. What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands**
```
The result is
$ 2.5.0 :008 > puts "It's a palindrome!" if s == s.reverse
It's a palindrome!
 => nil 

Changing the variable
$ 2.5.0 :009 > s = "onomatopeia"
 => "onomatopeia" 

Testing
$ 2.5.0 :010 > puts "It's a palindrome!" if s == s.reverse
 => nil
```

## 4.2.4 Method definitions

**1. By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9.**
```
2.5.0 :011 > def palindrome_tester(s)
2.5.0 :012?>   if s == s.reverse
2.5.0 :013?>     puts "It's a palindrome!"
2.5.0 :014?>     else
2.5.0 :015?>     puts "It's not a palindrome."
2.5.0 :016?>     end
2.5.0 :017?>   end
 => :palindrome_tester 
```

**2. By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.**
```
$ 2.5.0 :019 > palindrome_tester("racecar")
It's a palindrome!
 => nil 

$ 2.5.0 :020 > palindrome_tester("onomatopeia")
It's not a palindrome.
 => nil 
```

**3. By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.**
```
$ 2.5.0 :023 > palindrome_tester("racecar").nil?
It's a palindrome!
 => true 
```

## 4.3.1 Arrays and ranges

**1. Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.**
```
$ 2.5.0 :024 > a = "A man, a plan, a canal, Panama".split(', ')
 => ["A man", "a plan", "a canal", "Panama"]
```

**2. Assign s to the string resulting from joining a on nothing.**
```
$ 2.5.0 :025 > s = a.join
 => "A mana plana canalPanama" 
```

**3. Split s on whitespace and rejoin on nothing. Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.**
```
>> Split s on whitespace
$ 2.5.0 :028 > s = s.split(' ')
 => ["A", "mana", "plana", "canalPanama"] 

>> Rejoin on nothing
$ 2.5.0 :044 > s = s.join
 => "AmanaplanacanalPanama"

>> Palindrome Test
$ 2.5.0 :046 > palindrome_tester(s)
It's not a palindrome.
 => nil

$ 2.5.0 :049 > palindrome_tester(s.downcase)
It's a palindrome!
 => nil 
```

**4. What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array.**
```
>> Converting to array
$ 2.5.0 :051 > n = ('a'..'z').to_a
 => ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"] 

>> Selecting element 7
$ 2.5.0 :052 > n[7]
 => "h" 

>> Reversing array
$ 2.5.0 :056 > n_reverse = n.reverse
 => ["z", "y", "x", "w", "v", "u", "t", "s", "r", "q", "p", "o", "n", "m", "l", "k", "j", "i", "h", "g", "f", "e", "d", "c", "b", "a"] 

>> Selecting element 7
$ 2.5.0 :057 > n_reverse[7]
 => "s" 
```

## 4.3.2 Blocks

**1. Using the range 0..16, print out the first 17 powers of 2.**
```
$ 2.5.0 :070 > (0..16).map { |i| 2**i}
 => [1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536] 
```

**2. Define a method called yeller that takes in an array of characters and returns a string with an ALLCAPS version of the input. Verify that yeller([’o’, ’l’, ’d’]) returns "OLD". Hint: Combine map, upcase, and join.**
```
>> def yeller(arr)
>>   s = arr.map { |char| char.upcase }
>>   s.join
>> end
 => :yeller 
2.5.0 :005 > yeller(['o', 'l', 'd'])
 => "OLD" 
```

**3. Define a method called random_subdomain that returns a randomly generated string of eight letters.**
```
>> def random_subdomain
>>   ('a'..'z').to_a.shuffle[0..7].join
>> end
 => :random_subdomain

2.5.0 :014 > random_subdomain
 => "ryatimob" 
```

**4. By replacing the question marks in Listing 4.12 with the appropriate methods, combine split, shuffle, and join to write a function that shuffles the letters in a given string.**
```
>> def string_shuffle(s)
>>   s.split('').shuffle.join
>> end
 => :string_shuffle

2.5.0 :022 > string_shuffle('foobar')
 => "faboro" 
```

## 4.3.3 Hashes and symbols

**1. Define a hash with the keys ’one’, ’two’, and ’three’, and the values ’uno’, ’dos’, and ’tres’. Iterate over the hash, and for each key/value pair print out "’#{key}’ in Spanish is ’#{value}’".**
```
>> my_hash = { one: "uno", two: "dos", three: "tres"}
>>   {:one=>"uno", :two=>"dos", :three=>"tres"} 

>> my_hash.each do |key, value|
>>     puts "#{key} in spanish is #{value}"
>> end

one in spanish is uno
two in spanish is dos
three in spanish is tres
 => {:one=>"uno", :two=>"dos", :three=>"tres"} 

```

**2. Create three hashes called person1, person2, and person3, with first and last names under the keys :first and :last. Then create a params hash so that params[:father] is person1, params[:mother] is person2, and params[:child] is person3. Verify that, for example, params[:father][:first] has the right value.**
```
> person1 = { first: 'Felipe', last: 'Kosouski'}
 => {:first=>"Felipe", :last=>"Kosouski"} 

> person2 = { first: 'João', last: 'Santos'}
 => {:first=>"João", :last=>"Santos"} 

> person3 = { first: 'Gabriella', last: 'Carioca'}
 => {:first=>"Gabriella", :last=>"Carioca"} 

> params = { father: person1, mother: person2, child: person3}
 => {:father=>{:first=>"Felipe", :last=>"Kosouski"}, :mother=>{:first=>"João", :last=>"Santos"}, :child=>{:first=>"Gabriella", :last=>"Carioca"}} 

> params[:father][:first]
 => "Felipe" 
```

**3. Define a hash with symbol keys corresponding to name, email, and a “password digest”, and values equal to your name, your email address, and a random string of 16 lower-case letters.**
```
> person = { name: "Felipe Kosouski", email: "felipe.kosouski@gmail.com", password_digest (('a'..'z').to_a.shuffle[0..15].join)}
 => {:name=>"Felipe Kosouski", :email=>"felipe.kosouski@gmail.com", :password_digest=>"eisncqxpazlytufh"} 
```

**4. Find an online version of the Ruby API and read about the Hash method merge. What is the value of the following expression? `{ "a" => 100, "b" => 200 }.merge({ "b" => 300 })`**
```
 => {"a"=>100, "b"=>300} 
The expression merges the two hashes. The duplicated key from the second hash will substitute the key => value from the first
```

## 4.4.1 Constructors

**1. What is the literal constructor for the range of integers from 1 to 10?**
```
> n = (1..10)
```

**2. What is the constructor using the Range class and the new method? Hint: new takes two arguments in this context.**
```
> n1 = Range.new(1, 10)
 => 1..10 
```

**3. Confirm using the == operator that the literal and named constructors from the previous two exercises are identical.**
```
> n == n1
 => true 
```

## 4.4.2 Class inheritance

**1. What is the class hierarchy for a range? For a hash? For a symbol?**
```
Range
> (1..10).class
 => Range 
> (1..10).class.superclass
 => Object 
> (1..10).class.superclass.superclass
 => BasicObject 
> (1..10).class.superclass.superclass.superclass
 => nil 

Hash
> b = {}
 => {} 
> b.class
 => Hash 
> b.class.superclass
 => Object 
> b.class.superclass.superclass
 => BasicObject 
> b.class.superclass.superclass.superclass
 => nil 

Symbol
> :c.class
 => Symbol 
> :c.class.superclass
 => Object 
> :c.class.superclass.superclass
 => BasicObject 
> :c.class.superclass.superclass.superclass
 => nil 
```

**2. Confirm that the method shown in Listing 4.15 works even if we replace self.reverse with just reverse.**
```
class Word < String
  def palindrome?
     self == reverse
  end
end
 => :palindrome? 

> s = Word.new("level")
 => "level" 
> s.palindrome?
 => true 
```

## 4.4.3 Modifying built-in classes

**1. Verify that “racecar” is a palindrome and “onomatopoeia” is not. What about the name of the South Indian language “Malayalam”? Hint: Downcase it first.**
```
> "racecar".palindrome?
 => true 

> "onomatopeia".palindrome?
 => false 

> "Malayalam".downcase().palindrome?
 => true 
```

**2. Using Listing 4.16 as a guide, add a shuffle method to the String class. Hint: Refer to Listing 4.12.**
```
> class String
>   def shuffle
>     self.split('').shuffle.join
>   end
> end
 => :shuffle 

>> "foobar".shuffle
 => "robaof" 
```

**3. Verify that Listing 4.16 works even if you remove self..**
```
> class String
>   def shuffle
>     split('').shuffle.join
>   end
> end
 => :shuffle 

> "foobar".shuffle
 => "foaobr" 
```

## 4.4.4 A controller class

**1. By running the Rails console in the toy app’s directory from Chapter 2, confirm that you can create a user object using User.new.**
```
> user = User.new
 => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>
```

**2. Determine the class hierarchy of the user object.**
```
> user.class
 => User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime) 

> user.class.superclass
 => ApplicationRecord(abstract) 

> user.class.superclass.superclass
 => ActiveRecord::Base 

> user.class.superclass.superclass.superclass
 => Object 

> user.class.superclass.superclass.superclass.superclass
 => BasicObject 

> user.class.superclass.superclass.superclass.superclass.superclass
 => nil 
```

## 4.4.5 A user class

**1. In the example User class, change from name to separate first and last name attributes, and then add a method called full_name that returns the first and last names separated by a space. Use it to replace the use of name in the formatted email method.**
```
class User
  attr_accessor :first, :last, :full_name, :email

  def initialize(attributes = {})
    @first = attributes[:first]
    @last = attributes[:last]
    @full_name = attributes[:full_name]
    @email = attributes[:email]
  end

  def formatted_email
    "#{@full_name} <#{@email}>"
  end

  def full_name
    "#{@first} #{@last}"
  end
end
```

**2. Add a method called alphabetical_name that returns the last name and first name separated by comma-space.**
```
  def alphabetical_name
    "#{@last}, #{@first}"
  end
```

**3. Verify that full_name.split is the same as alphabetical_name.split(’, ’).reverse.**
```
> user.full_name.split == user.alphabetical_name.split(', ').reverse
 => true 
```
