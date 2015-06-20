[Back to home](Home.md)

# Chrome - dev tools

******

* Chrome Dev Tools docs - <https://developer.chrome.com/devtools>

******

## How to edit javascript in the same way you could edit HTML and CSS in dev tools

* MY SO question - <http://stackoverflow.com/questions/30744802/how-can-i-recompile-and-update-javascript-in-chrome-dev-tools> 
* Another potential answer - <https://community.sugarcrm.com/sugarcrm/topics/testing_changes_in_js_is_excruciatingly_slow_is_there_a_workaround_to_repair_rebuild>

I seem to have found a way to get this to work, need to:

* **Make sure the file you are trying to edit is one that is being loaded by the browser**  
i.e. not a precompiled - and unused - js  file that the browser detected and is displaying in the "source" tabs
* **It seems you need the ability to save to disk.**
I was able to do this by righ