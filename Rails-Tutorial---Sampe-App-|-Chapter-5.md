**Answers**

## 5.1.1 Site navigation

**1. It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8**
```
>> curl -OL cdn.learnenough.com/kitten.jpg
```

**2. Using the mv command, move kitten.jpg to the correct asset directory for images **
```
$ mv kitten.jpg app/assets/images/
```

**3. Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.**
```
<%= image_tag("kitten.jpg", alt: "Kitten") %>
```

## 5.1.2 Bootstrap and custom CSS

**1. Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.**
[See screenshot](https://imgur.com/2sh4W03)

**2. By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.**
[See Screenshot](https://imgur.com/SEyKo0w)

## 5.1.3 Partials

**1. Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For convenience, cut the default header rather than just deleting it.**
[See Screenshot](https://imgur.com/YXT5wTM)

**2. Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case.**
```
$ rails test
>> Error:
StaticPagesControllerTest#test_should_get_about:
ActionView::Template::Error: Missing partial layouts/_rails_default with {:locale=>[:en], :formats=>[:html], :variants=>[], :handlers=>[:raw, :erb, :html, :builder, :ruby, :coffee, :jbuilder]}. Searched in:
  * "/home/felipe/Documentos/Web5/sample_app/app/views"
```

**3. Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again.**
```
$ rails test
>> # Running:

5/2: [=========================                                       ] 40% Time: 00:00:07,  ETA: 00:00:1.  
5/3: [======================================                          ] 60% Time: 00:00:07,  ETA: 00:00:0.  
5/4: [===================================================             ] 80% Time: 00:00:07,  ETA: 00:00:0.  
5/5: [================================================================] 100% Time: 00:00:07, Time: 00:00:07
.
Finished in 7.78418s
5 tests, 9 assertions, 0 failures, 0 errors, 0 skips
```

## 5.2 Sass and the asset pipeline

**1. As suggested in Section 5.2.2, go through the steps to convert the footer CSS from Listing 5.17 to Listing 5.20 to SCSS by hand.**
```
footer {
  margin-top: 45px;
  padding-top: 5px;
  border-top: 1px solid $gray-medium-light;
  color: $gray-light;
  a {
    color: $gray;
    &:hover {
      color: $gray-darker;
    }
  }
  small {
    float: left;
  }
  ul {
    float: right;
    list-style: none;
    li {
      float: left;
      margin-left: 15px;
    }
  }
}
```

## 5.3 Layout links

**1. It’s possible to use a named route other than the default using the as: option. Drawing inspiration from this famous Far Side comic strip, change the route for the Help page to use helf (Listing 5.29).**
```
>> get '/help', to: 'static_pages#help', as: 'helf'
```

**2. Confirm that the tests are now red. Get them to green by updating the route in Listing 5.28.**
```
$ rails test

>> E 4/2: [================================                                ] 50% Time: 00:00:07,  ETA: 00:00:09

Error:
StaticPagesControllerTest#test_should_get_help:
NameError: undefined local variable or method `help_url' for #<StaticPagesControllerTest:0x00000000069c2060>
    test/controllers/static_pages_controller_test.rb:15:in `block in <class:StaticPagesControllerTest>'
```

**3. Revert the changes from these exercises using Undo.**
```
ok
```

## 5.3.3 Using named routes

**1. Update the layout links to use the helf route from Listing 5.29.**
```
>> <li><%= link_to "Help", helf_path %></li>
```

**2. Revert the changes using Undo.**
```
ok
```

## 5.3.4 Layout link tests

**1. In the footer partial, change about_path to contact_path and verify that the tests catch the error.**
```
$ rails test:integration
>> FAIL["test_layout_links", Minitest::Result, 0.4950450850010384]
 test_layout_links#Minitest::Result (0.50s)
        Expected at least 1 element matching "a[href="/about"]", found 0..
        Expected 0 to be >= 1.
        test/integration/site_layout_test.rb:9:in `block in <class:SiteLayoutTest>'

  1/1: [===============================================================] 100% Time: 00:00:00, Time: 00:00:00
F

Failure:
SiteLayoutTest#test_layout_links [/home/felipe/Documentos/Web5/sample_app/test/integration/site_layout_test.rb:9]:
Expected at least 1 element matching "a[href="/about"]", found 0..
Expected 0 to be >= 1.

```

**2. It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)**
```
test "full title helper" do
    assert_equal full_title, "Ruby on Rails Tutorial Sample App"
    assert_equal full_title("Help"), "Help | Ruby on Rails Tutorial Sample App"
  end
```

## 5.4.1 Users controller

**1. Per Table 5.1, change the route in Listing 5.41 to use signup_path instead of users_new_url.**
```
test "should get new" do
    get sign_up_path
    assert_response :success
end
```

**2. The route in the previous exercise doesn’t yet exist, so confirm that the tests are now red. (This is intended to help us get comfortable with the red/green flow of Test Driven Development (TDD, Box 3.3); we’ll get the tests back to green in Section 5.4.2.)**
```
$ rails test
# Running:

ERROR["test_should_get_new", Minitest::Result, 0.11761038899999221]
 test_should_get_new#Minitest::Result (0.12s)
NameError:         NameError: undefined local variable or method `sign_up_path' for #<UsersControllerTest:0x00000000049a3e78>
            test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'

E 7/0: [                                                                 ] 0% Time: 00:00:00,  ETA: ??:??:??

Error:
UsersControllerTest#test_should_get_new:
NameError: undefined local variable or method `sign_up_path' for #<UsersControllerTest:0x00000000049a3e78>
    test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'
```

## 5.4.2 Signup URL

**1. If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.**
```
test "should get new" do
    get signup_path
    assert_response :success
end
```

**2. In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.**
```
>> #get '/signup', to: 'users#new'

$ rails test
>> # Running:

ERROR["test_should_get_new", Minitest::Result, 0.1377684659996703]
 test_should_get_new#Minitest::Result (0.14s)
NameError:         NameError: undefined local variable or method `signup_path' for #<UsersControllerTest:0x00000000037980a8>
            test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'

E 7/0: [                                                                 ] 0% Time: 00:00:00,  ETA: ??:??:??

Error:
UsersControllerTest#test_should_get_new:
NameError: undefined local variable or method `signup_path' for #<UsersControllerTest:0x00000000037980a8>
    test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'

```

**3. In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36.**
```
get signup_path
    assert_select "title", full_title("Sign up")

$ rails test
>> # Running:

7/3: [==========================                                      ] 42% Time: 00:00:00,  ETA: 00:00:..  
7/5: [=============================================                   ] 71% Time: 00:00:00,  ETA: 00:00:..  
7/7: [===============================================================] 100% Time: 00:00:00, Time: 00:00:00
.
Finished in 0.53253s
7 tests, 18 assertions, 0 failures, 0 errors, 0 skips

```