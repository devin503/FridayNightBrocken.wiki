# Selectable Character Files

### What is a selectable character file?

It's basically a JSON containing information on a character. The JSONs are read when loading the Character Select screen, if you haven't disabled it in the Options menu.

## Creating a Selectable Character File

I'll be including screenshots with this.

From the Master Editor Menu, select the *Selectable Character Editor* option.

![](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/mem.png)

The game will prompt you to enter a character name. This will load your character in the editor automatically for you.

![](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/entername.png)

In the editor, fill in each field.

![](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/mainscreen.png)

If your character has a HEY animation, check the has hey box and type the name on the character JSON. Once you finish, your screen should look similar to this:

![](https://github.com/devin503/FridayNightBrocken/raw/main/assets/exclude/charselthing/withNewInfo.png)

(*Note: The death sprite WILL disappear if your character and death character fields are the same!*)

![example of separate death from normal](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/sepExample.png)

Save your file with the same name as in the Character name field to `mods/selectable`.

## Selecting your character

When selecting a song in Freeplay, the character select screen will appear unless you disable it in the Options menu, or hold SHIFT to open the chart editor. Press SPACE when prompted. By default, the BF used in the song will be shown. Use the <- and -> buttons to navigate to your character.

![](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/inCharSel.png)

If your character has a HEY animation and it matches an animation in the JSON, your animation will be played when you click start.

![](https://raw.githubusercontent.com/devin503/FridayNightBrocken/main/assets/exclude/charselthing/HEY.png)

## The basic variables (for manual JSON creation)

If you feel like creating a JSON on your own, here's the variables you'll need.

`friendlyName` - This name will appear on the Character Select screen when your character is on screen.
`characterName` - This is the name you pick for your character when using the Chart Editor.
`hasHey` - Set this to true if you have a hey animation. Otherwise set it to false.
`heyName` - If you have a hey animation but its name isn't just the default of "hey", set it here. Set it to "hey" if you set hasHey to false.
`deathCharacter` - If your character is either a variation of another, or it's a character that doesn't have death animations, you can specify the name of another character to load on the Game Over screen.

I recommend saving your JSON as the value of `characterName`, so if that variable is set to `bruh`, save it as `bruh.json` in `mods/selectable`. At the moment there's no support for other mod directories having it.
### Example JSON (Use this if you want to manually create a JSON.)
```json
{
	"friendlyName": "Flamestarter",
	"hasHey": true,
	"deathCharacter": "arson",
	"heyName": "hey",
	"characterName": "arson"
}
```