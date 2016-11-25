[Back to home](Home) 

PHP - miscellaneous
=====================

Online PHP fiddles
-------------------

* viper-7.com - currently down
* https://3v4l.org/   - runs code on 150+ PHP binaries

----------------------------------------------------------------------------------
"clean URL + front controller" vs. page controllers
----------------------------------------------------

When using a clean url + front controller pattern the following problems occur:

### Major problems

* **The install is no longer "drag and drop"**  - and its definitely not drag and drop
into **any directory** (within the doc root) - like a page controller is.  
Admittedly, the app install probably won't be totally "drag and drop" anyway, but at least
a page controller will get you to a wordpress style "install page" where the app can 
provide  "error" messages and feedback - which is hugely encouraging.  
With URL rewrites, during the install, you and your team members will be in the dark 
until properly configured virtual server is setup. Unless you
have a properly maintained shell script that does setup. but even then: 
    * the shell script won't be very portable to other team members
    * its more work to write and maintain the shell code

#### ON the issue of selecting the virtual server
 
Its impossible to try match the - redirect containing - virtual server by  IP address  
(e.g. what if your development laptop gets a DHCP assigned IP address) so you usually end
up using `hostname` for the virtual server selection, this means:
* you have to do a domain redirect via `/etc/hosts` which in turn means
    * you can't view the development site and the production side simultaneously
    * you have to deal with problems related to caching of the `/etc/hosts` configs
    * because the browser address bar shows an identical url for the production and
      development sites, its difficult to know which website you are looking at!  
* It should be possible to use a `listen <wildcard IP:specific port number>` for 
selection of the - redirect containing - virtual server, this could work for 
    * incoming mobile requests
    * and local requests

* but you will still have a non-standard hardcoded virtual server config containing 
    * hardcoded (document) `root` `path/to/application/dir`.  
        * this means you have to put the project into the exact directory matching 
the hard coded document `root` - **and not change any part of the path**
     * non-standard port to have to use and remember

#### non-flexible url structure

e.g. you can't use `myapp.com/contact`, it has to be `myapp.com/static/contact`
and you can't use `myapp.com/blog/2010/september/announcements`

### Minor problems

#### non-obvious / slightly confusing relationship between clean URI's which are just a string
 and file paths folders which are hierarchical. 

e.g. for:

* assets
    * wireframes and 
    * UI flow diagrams  
* views

e.g. you want to make a wireframe for a URL `myapp.com/accounts/changepassword`, so you create a XCF
document file: `changepassword.xcf` and put it in folder 
`/app_project/assets/wireframes/accounts/changepassword` and you do something similar for a view,
and then you find that this makes you think the clean URI `accounts/changepassword` also relates
to a folder/file arrangement but it doesn't its essentially just a string - that looks like a folder
and file.
where files and folders would have a hierarchy like:

```
    └── wireframes
        ├── existing_views
        │   ├── rate--process_rate_category_form.xcf
        │   └── root.xcf
        └── proposed_views
            ├── rate
            │   ├── item_builder--display_form_2.xcf
            │   ├── item_builder--display_form_3.xcf
            │   └── item_builder--display_results.xcf
            └── root_url--work_item_builder--form_1.xcf
```

whereas clean urls are just a collection of strings in the same namespace, e.g.

```
    ├── item_builder--display_form_2.xcf
    ├── item_builder--display_form_3.xcf
    ├── item_builder--display_results.xcf
```

 i.e. you might be confused for
 a minute when you go to find a controller, but then you remember that the controller for that URL is
 basically a method: `changepassword` in the controller classes `accounts`

#### non-obvious / slightly confusing relationship between controller class name for URL and content
As it applies to naming controllers and finding them, knowing only the URL.  
And also to the reconciliation between controller class, URL and page content.
i.e. the codeigniter style URLs are not too bad as the controller always is hard coded to the URL.  
So you can then say, this controller class will be responsible for this **group** of URL's.
but the laravel controller classes could be any thing as they are totally disconnected.  
With the laravel architecture, I ended up getting caught up in the object oriented ideas, like the controller
class + methods being responsibly for some category of task or "thing", e.g, *this class will be used to
manage user accounts* when . The correct thinking should be:

> this controller+method is used to handle this this URL - i.e. this IS the PHP for this
URL.
And therefore the class name is just a downstream consequence of what ever the URL naming/grouping
is, and probably should not be the other way around, where the URL naming is a downstream consequence
of what classes you've written.

I think the URL should just match what the content is, ideally in a way that's obvious to the 
user and outside world in general e.g. google bot.

What I like about the page controller method, is that because the file name for the controller
code **is the URL** its very obvious that this PHP controller code is specific to this 
URL.

* An init component that is written on the assumption it will
**always** be called, and therefore may not be re-usable for requests made to URL's
which you can't easily rewrite, e.g. requests made from the google auth API.
* * the app won't be portable across webservers - i.e. it will
only work on nginx and not apache, local PHP cli servers etc

### General considerations

* a web server rewritten "clean url" - by default - means you also MUST have a front
controller pattern.  
On a side note: the opposite is not true - you can have a front controller - *without* clean
url's - e.g. just make all links point to `frontcontroller.php?page=dashboard&userid=1234`