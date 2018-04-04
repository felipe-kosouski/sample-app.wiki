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
