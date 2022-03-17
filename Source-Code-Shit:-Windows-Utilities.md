The WindowsUtils class contains a few utilities for Windows. These utilities *only* work on Windows, unless you're using Wine.

## System information functions

### getRemainingBattery

This function calls PowerShell with arguments to run the `setx` command with instructions to set an environment variable named CURBATTERY to the output of `(Get-WmiObject Win32_Battery).EstimatedChargeRemaining`. Doesn't work on desktops or laptops that don't have a battery inserted. It then returns said value.

### getCurrentUser

This function returns the USERNAME variable from your system environment.

### getCurrentWinNTVersion

This function checks an environment variable named `NT_VERSION` and returns the Windows version associated with it. Below is a map of versions that are registered in the source code:

```haxe
        "5.0" => "Windows 2000", // I doubt anyone would run FNF on that old of an OS but still.
        "5.1" => "Windows XP", // You're cool, but you should upgrade. Unless you're in a VM. Lol
        "6.0" => "Windows Vista", // Yes, Vista was nice.
        "6.1" => "Windows 7", // Good old Windows 7. I miss it. #RIPWindows7
        "6.2" => "Windows 8", // Ugh, why'd they have to remove the start menu :sob:
        "6.3" => "Windows 8.1", // BRINGING BACK THE START **BUTTON** IS NOT THE SAME AS BRINGING BACK THE START **MENU**, MICROSOFT!
        "10.0" => "Windows 10 OR Windows 11" // Also 11 since that shit doesn't have its own NT version for some reason!!
```

To set this environment variable, open `sysdm.cpl`, then head to Advanced > Environment Variables. Create a new environment variable named "NT_VERSION" and set it to any *number* version above. I suggest going for the one associated with your PC's OS. For example, 10.0 for Windows 10 or Windows 11.

### getPCMemoryAsString

This function checks an environment variable named "SYSMEMORY" and returns your PC's ram, usually in GB unless you're somehow playing the game on a system with less than 1GB RAM. Massive respect if you are.

To set this environment variable, just run the following command in PowerShell (it's gotta be PowerShell, CMD won't work!): `setx SYSMEMORY (Get-WmiObject Win32_PhysicalMemory).Capacity`

### getBasics

This function creates an array, then pushes the return values of the above functions (excluding battery), in addition to the `NT_VERSION` environment variable and your PC's name. The return is a string of the array's contents, separated by new lines.

## System functions

These functions are *untested* at the moment. **I am not liable if your game gets quarantined by your computer's antivirus due to being found suspicious!!**

### copyExternalFileToGameFolder(file:String, path:String)

Copies a file from outside of your game folder to the game's folder. Lets you decide where to save.

### elevateProgram

Elevates a program. I dunno if it works.