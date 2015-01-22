The confluence of recent events, such as 

* more developers contributing to Paco, 
* Android moving to Android Studio (Intellij) and Gradle, 
* clunky build that accreted along the way and has some technical debt, and 
* the prospect of ditching GWT for Angular,

gives pause for what could be better in the build system.

Here are some features we need:

### IDE support for ease of Java development and iOS development
* Editing, building, debugging, dist packaging (optional) for Android
* Editing, building, debugging, dist packaging (optional) for Appengine Java Server + GWT
* Editing, building, debugging, dist packaging (optional) for Shared Java
* Editing, building, debugging, dist packaging (optional) for Shared Javascript, css, etc..
* Editing, building, debugging, dist packaging (optional) for iOS

### Commandline build
* Android app build, install
    * Android library projects for re-use (currently not used)
* AppEngine Java server
    * Java build
    * GWT modules pre-compilation
    * run local server (with hot updates to speed interactive development)
    * debug local server (with hot updates to speed interactive development)
    * deployment module configuration and packaging
        * ear bundles, war bundles, upload, rollback, etc..
* Shared libraries used by Android, Server and possibly other components
* Shared Javascript libraries and resources used by iOS, Android, AppEngine Server
* iOS build

### Other goals for the build system
* Easy to use (debugging gwt + appengine in particular)
    * build runs locally by default (if mvn then reconfigure to not check repos on build as default)
* Clean separation between the source repository and the build directories so that we do not get needless noise in the git reports (e.g. git status) due to untracked files created in the build.

Future: IDE for ease of embedded development for integrating custom sensors and actuators (think AVR & TI mcu's)