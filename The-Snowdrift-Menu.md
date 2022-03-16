This menu is basically just a menu for options I have yet to put into other categories, and they "hang out" with a character named Snowdrift, who'll explain the options in-game if you press H while in the menu. (Fun fact: They're playable! I might change this in the future so you have to visit them in this menu enough times first.)

While you can press the H key and get explanations from there, this wiki page will also explain each option.

### Small Screen Fix

```
In-game dialogue:

What's up?

Oh, the Small Screen Fix! I came up with this one.

If you turn this on, I'll do some things and move some UI elements that would be hidden by the Windows taskbar on smaller screens, usually to the top of the window in menus, or just above the time bar in songs.

Although... There are a few things I won't move...

I won't move the Psych Engine version text in the main menu, nor will I move the health bar.

You'll have to enable Downscroll in the Gameplay settings to move the health bar. So sorry!

Anyway, I hope you'll find this option useful if you're playing on a smaller screen! Let me know if you have any other questions.
```

(No, Snowdrift didn't actually make it. I did. - devin)

This option is mostly useful for those playing on smaller screens, such as those with a resolution of 1366x78 or lower. Pretty much all it does is move a few UI elements to the top of the window in the menus, or just below the time bar in songs. I don't set it up to move the Psych version text in the main menu, nor do I set it up to move the health bar. The latter is because it's usually already visible, while the former is because the version text is actually made of multiple variables that have the exact same name.

### Skip Character Select

*No in-game dialogue yet.*

This option disables the Character Select screen when selecting a song from the Freeplay menu, or a week from the Story menu. This should hopefully save a bit of time in getting you to your song.

### Autoload chart autosave

```
In-game dialogue:

What's up?

You're wondering what the chart autosave option is for?

I'll explain to the best of my abilities.

By default, Psych Engine saves your work when you press ENTER, ESCAPE, or BACKSPACE in the chart editor. This autosave is stored in your game save data, which means if you click the Load Autosave button in the chart editor, your previous work gets loaded and you can resume from where you left off.

If you have this option enabled, though, I'll do some magic to get your autosave loaded when you open the chart editor from the Editors menu, as long as you haven't played a song before then.

If you play a song before opening the Editors menu, this option will be ignored regardless and your last played song will be loaded in the editor. A similar thing also applies if you have no autosaved chart and you're opening the chart editor for the first time.

Anyway, I hope this option may come in handy if you use the chart editor a lot! Let me know if you have any other questions.
```

(you're not doing any magic...)

This option allows you to automatically load the autosaved chart when you access the chart editor from the Master Editors Menu, as long as the following criteria are met:

1. You have an autosave
2. You haven't played any songs in Freeplay mode
3. You haven't played through any weeks in Story mode

## Debug-only options

### (Windows) Show PC Info in Main Menu

*No in-game dialogue yet.*

Toggles showing your OS, PC name, username, and memory in the Main Menu.

To get this to work, follow these steps:
1. Open a PowerShell window (it's gotta be PowerShell, CMD won't work!)
2. Type `setx SYSMEMORY $(Get-WmiObject Win32_PhysicalMemory).Capacity` and press enter. Verify that it worked with `cmd /c echo %SYSMEMORY`.
3. Press `WINDOWS` and `R` at the same time to bring up the run dialogue box. Type `sysdm.cpl` and press enter.
4. After confirming the UAC prompt, click on the Advanced tab and then click on Environment Variables.
5. Create a new User variable. Call it "NT_VERSION" and set it to the first *two* numbers in the version seen when you open a cmd window (10.0 for Windows 10). You can set it to one of the following, depending on your Windows version (or if you feel like messing with the game).
```
5.0 - Windows 2000 (How tf?)
5.1 - Windows XP (Nice. But how?)
6.0 - Windows Vista (Nice lmao)
6.1 - Windows 7 (rip windows 7)
6.2 - Windows 8
6.3 - Windows 8.1
10.0 - Windows 10/11 (Microsoft didn't change the NT version with Windows 11.)
```