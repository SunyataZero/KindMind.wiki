### App ideas
##### Brainstorming
##### Is this app suitable for Android?
Specific features for Android: Portability, notifications, implicit intents, layout supported by Android, widgets, etc ...

##### What is the goal?
Financial, learning, open source, contribution to community, building a structure that can be used for other apps, ...

### GUI design
* [Google apps as examples](https://play.google.com/store/apps/developer?id=Google+Inc.)
* [Design | Android Developers](https://developer.android.com/design/index.html)
* [Android Design in Action](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc8j2B95zGMb8muZvrIy-wcF)
* [**Google I/O 2013 - Android Design for UI Developers**](https://www.youtube.com/watch?v=Jl3-lzlzOJI)
* [Structure in Android App Design](https://www.youtube.com/watch?v=XpqyiBR0lJ4)
##### Use cases
##### [Evolus Pencil](http://pencil.evolus.vn/Stencils-Templates.html)
##### [Creative Commons Search](http://search.creativecommons.org/)

### Alpha version
Feature development still in process. Suggestions for features taken from the users

### Beta version
Auto tests can be written now since the application structure will be fairly stable

Auto tests run before each beta release

*Testing: Robotium, Robolectric, (Uiautomator), Unit testing (details?)*

Monkey
http://developer.android.com/tools/help/monkey.html


http://developer.android.com/training/activity-testing/activity-unit-testing.html


##### Graphics
+Icons (GIMP, also see android asset studio below)
+Colors (see android asset studio below)
+[Android Asset Studio](http://android-ui-utils.googlecode.com/hg/asset-studio/dist/index.html)

### Release version "1.0"

setting debuggable to false in manifest

##### Optimizing
Proguard http://proguard.sourceforge.net/ or dexguad

##### Refactoring
DDMS perspective

memory leaks: cursors, running threads, non-static inner/anonymous classes

cpu: dmtracedump, systrace

Really good article about memory and thread leaks (contains an overview at the end):
http://www.androiddesignpatterns.com/2013/04/activitys-threads-memory-leaks.html

Running Lint

Activating Strictmode (only in debug)


##### Removing verbose logs
Please make sure that any verbose logs are removed (debug logs are automatically removed)

Some ways to do this:

http://stackoverflow.com/questions/2018263/android-logging

http://stackoverflow.com/questions/2446248/remove-all-debug-logging-calls-before-publishing-are-there-tools-to-do-this

##### Licenses etc
Open source licenses

##### User text and media
For example for Google Play

##### Documentation

http://www.stack.nl/~dimitri/doxygen/manual/index.html

##### Analysis of project
What was good, what can be improved for the next project, how has the process influenced the maintainability of the software?

##### Promoting the app

http://blog.muhammada.li/where-to-promote-android-apps
