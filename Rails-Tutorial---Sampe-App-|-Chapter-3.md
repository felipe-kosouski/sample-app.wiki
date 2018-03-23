**Answers**

## 3.1 Sample app setup

**1. Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.**

[See Screenshot](https://imgur.com/e9yHUGv)

**2. By visiting the root route on the production server, verify that the deployment to Heroku succeeded.**
[See Screenshot](https://imgur.com/HJdJFfi)

## 3.2 Static pages

**1. Generate a controller called Foo with actions bar and baz.**
```
$ rails generate controller Foo bar baz
>> Running via Spring preloader in process 6712
      create  app/controllers/foo_controller.rb
       route  get 'foo/baz'
       route  get 'foo/bar'
      invoke  erb
      create    app/views/foo
      create    app/views/foo/bar.html.erb
      create    app/views/foo/baz.html.erb
      invoke  test_unit
      create    test/controllers/foo_controller_test.rb
      invoke  helper
      create    app/helpers/foo_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/foo.coffee
      invoke    scss
      create      app/assets/stylesheets/foo.scss
```

**2. By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.**
```
$ rails destroy controller Foo bar baz
>> Running via Spring preloader in process 7032
      remove  app/controllers/foo_controller.rb
       route  get 'foo/baz'
       route  get 'foo/bar'
      invoke  erb
      remove    app/views/foo
      remove    app/views/foo/bar.html.erb
      remove    app/views/foo/baz.html.erb
      invoke  test_unit
      remove    test/controllers/foo_controller_test.rb
      invoke  helper
      remove    app/helpers/foo_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      remove      app/assets/javascripts/foo.coffee
      invoke    scss
      remove      app/assets/stylesheets/foo.scss
```

## 3.4.2 Adding page titles (Green)

**1. You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green.**
```
require 'test_helper'

class StaticPagesControllerTest < ActionDispatch::IntegrationTest
  def setup
    @base_title = "Ruby on Rails Tutorial Sample App"
  end

  test "should get home" do
    get static_pages_home_url
    assert_response :success
    assert_select "title", "Home | #{@base_title}"
  end

  test "should get help" do
    get static_pages_help_url
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end

  test "should get about" do
    get static_pages_about_url
    assert_response :success
    assert_select "title", "About | #{@base_title}"
  end
end
```
```
$rails test
>> Finished in 0.206597s, 14.5210 runs/s, 29.0420 assertions/s.

3 runs, 6 assertions, 0 failures, 0 errors, 0 skips
```

## 3.4.3 Layouts and embedded Ruby (Refactor)

**1. Make a Contact page for the sample app.16 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40.**
```
>> app/test/controllers/static_pages_controller_test.rb
  test "should get contact" do
    get static_pages_contact_url
    assert_response :success
    assert_select "title", "Contact | #{@base_title}"
  end

>> app/config/routes.rb
   get 'static_pages/contact'

>> app/controllers/static_pages_controller.rb
  def contact

  end

>> $ touch app/views/static_pages/contact.html.erb

>> app/views/static_pages/contact.html.erb
  <% provide(:title, "Contact") %>
  <h1>Contact</h1>
    <p>
      Contact the Ruby on Rails Tutorial about the sample app at the
      <a href="http://www.railstutorial.org/contact">contact page</a>.
    </p>
```

## 3.4.4 Setting the root route

**1. Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.**
```
  test "should get root" do
    get root_url
    assert_response :success
  end
```

**2. Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.**
```
>> app/config/routes.rb
  #root 'static_pages#home'
  get  'static_pages/home'
  get 'static_pages/help'
  get 'static_pages/about'
  get 'static_pages/contact'

$ rails test
  # Running:

....EE

Error:
StaticPagesControllerTest#test_should_get_root:
NameError: undefined local variable or method `root_url' for #<StaticPagesControllerTest:0x0000000006ff5900>
    test/controllers/static_pages_controller_test.rb:9:in `block in <class:StaticPagesControllerTest>'

>> app/config/routes.rb
  root 'static_pages#home'
  get  'static_pages/home'
  get 'static_pages/help'
  get 'static_pages/about'
  get 'static_pages/contact'

$ rails test
  Finished in 0.464500s, 10.7643 runs/s, 19.3757 assertions/s.

5 runs, 9 assertions, 0 failures, 0 errors, 0 skips

```


