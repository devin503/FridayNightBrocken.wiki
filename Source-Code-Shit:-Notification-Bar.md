The FNBUINotificationBar class is an FlxSprite class meant to display a notification on screen. It just spans across the entire screen, so all you need to do is set the Y position. **A LUA THING IS COMING SOON!!**

## Setting up the Notification Bar

To set up a notification bar in the *source code*, just follow these steps.

0. If it's not already imported, import the class with the following line: `import random.dumb.FNBUINotificationBar;`
1. Declare a variable of type FNBUINotificationBar with any name.
2. In the create() function of your class, add lines like these, replacing `yourVar` with the name of your variable:
```haxe
yourVar = new FNBUINotificationBar('Some message here', 69);
add(yourVar);
add(yourVar.msgDisplay);
```
3. In any function (excluding new and update (unless you set up a bool to prevent it from repeatedly showing up for the latter)), add the following line, replacing 30 with any number of seconds as an *Int*: `yourVar.show(30);`

## Example

[Notification Bar Example using the Prelaunch Debug Substate](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/bambicam/bandicam%202022-03-16%2020-41-38-177.mp4)
