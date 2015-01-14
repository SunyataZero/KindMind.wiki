Here is a collection of bugs and other things which are good to know

#### Problem building after refactoring/moving a class
When moving/refactoing a class these things can happen:

- Some entries in the manifest file are not updated
- Xml end tags are not updated


#### "ActivityManager: Warning: Activity not started, its current task has been brought to the front"

This is because we havn't made any changes, so the system does not want to install again. We only need to rebuild the project and try again

http://stackoverflow.com/questions/3569315/activitymanager-warning-activity-not-started-its-current-task-has-been-brough


#### Widgets in emulator for api 19 is out of bounds

We can see this in the standard calendar widget


#### Android system bug: swiping when showing spinner in landscape does not update spinner

2014-03-03

http://stackoverflow.com/questions/13716593/actionbar-sherlock-tabs-wont-change-in-landscape-when-swiping
