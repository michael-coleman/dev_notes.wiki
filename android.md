[back to home](Home)

Android
=======


setup adb
---------

* `sudo apt-get install android-tools-adb`
* `sudo apt-get install android-tools-fastboot`
* `sudo -E adb start-server`
* Make sure developer options and USB debugging enabled on android
* `adb forward tcp:9222 localabstract:chrome_devtools_remote`
* go to `localhost:9222`
* `chrome://inspect/#devices`

------------------------------------------------------------------------------------

Good apps
---------

### Prevent screen timeout

#### Stay alive

* stay alive play store - <https://play.google.com/store/apps/details?id=com.synetics.stay.alive>
* tutorial - <http://gs3.wonderhowto.com/how-to/keep-your-samsung-galaxy-s3s-screen-awake-whenever-you-want-or-just-for-certain-apps-0149063/>

#### No screen off

* <https://play.google.com/store/apps/details?id=com.k2.no.screen.off>
