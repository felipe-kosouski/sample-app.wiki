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



