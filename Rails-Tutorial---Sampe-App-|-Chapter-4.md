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





