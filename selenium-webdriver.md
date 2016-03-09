[Back to home](Home.md)

# Selenium / Webdriver

------

## Official docs

### Selenium Webdriver

* "a guide to using the javascript bindings for Webdriver" <https://code.google.com/p/selenium/wiki/WebDriverJs#WebDriverJS_User’s_Guide>
* sourcecode for javascript bindings - <https://github.com/SeleniumHQ/selenium/blob/8f988e07cc316a48e0ff94d8ff823c95142532e9/javascript/webdriver/webdriver.js>
    * source (with a **worth reading** overview/explantion of the code) - <http://code.tutsplus.com/tutorials/an-introduction-to-webdriver-using-the-javascript-bindings--cms-21855>
* Node JS bindings on github (basically the source code you get when you 
run `npm install selenium-webdriver`)  
<https://github.com/SeleniumHQ/selenium/tree/master/javascript/node/selenium-webdriver>
### Chromedriver

* <https://sites.google.com/a/chromium.org/chromedriver/>

### Jasmine (node compatible version)
 
* <jasmine pivotal wedbsite>  
.  
.  
## How to guides

* REALLY GOOD explanation/intro - **webdriverjs + node + jasmine-node** - <http://engineering.wingify.com/posts/e2e-testing-with-webdriverjs-jasmine/>


------

## Installation
.  

### selenium / webdriver

this seems to install a WHOLE lot of packages in the dir
```
npm install selenium webdriver
```
i.e. will produce

```
$tree -L 3

.
└── node_modules
    └── selenium-webdriver
        ├── _base.js
        ├── builder.js
        ├── CHANGES.md
..
.
.etc (lots more files)
```
.  
.  
### Chromedriver

* <http://makandracards.com/makandra/29465-install-chromedriver-on-linux>
* ask ubuntu question - intersting but seems more related to python - <http://askubuntu.com/questions/584950/how-is-chromium-chromedriver-package-used>

**NOTE:** need to be sure its chromedriver-for-chrome *not chromium*

This seems to work
```
npm install chromedriver
```
as per usual this puts binary into sub-dir of `node_modules` so probably need to symlink
```
ln -s node_modules/chromedriver/bin/chromedriver chromedriver
```
.  
.  
### Jasmine


*  This links into more resources in the comments  - <http://stackoverflow.com/questions/22127452/whats-the-correct-way-to-use-jasmine-from-node>
* step by step guide nodejs, webdriver-selnium, node-jasmine.  
First shows running webdriverjs without jasmine - then running a spec with jasmine - <http://seleniumandtestng.blogspot.co.nz/2014/11/test-automation-using-nodejs-selenium.html>




------

## Usage

### Webdriver/Nodejs Begginers how to / Intro that works!

* WEbdriver <http://www.codechewing.com/library/beginners-guide-to-selenium-webdriverjs>

### Jasmine

* working example - <https://github.com/ericminio/webdriverjs-with-jasmine>
