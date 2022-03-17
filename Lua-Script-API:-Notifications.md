# Notifications

Notifications use the [FNBUINotificationBar](https://github.com/devin503/FridayNightBrocken/wiki/Source-Code-Shit:-Notification-Bar) functionality to display a message for a certain amount of time.

## Notification functions

### makeNotificationBar(y:Float)

Creates the notification bar. Specify the Y position to have it display where you want it to.

### addNotification(tag:String, msgText:String)

Adds a notification to the list.

### removeNotification(tag:String)

Removes the notification from the list.

### showNotification(tag:String, notificationLength:Int)

Shows the notification for a specified amount of time.