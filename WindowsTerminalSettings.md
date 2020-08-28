Configuration for Windows Terminal.

```
// To view the default settings, hold "alt" while clicking on the "Settings" button.
// For documentation on these settings, see: https://aka.ms/terminal-documentation

{
    "$schema": "https://aka.ms/terminal-profiles-schema",

    "defaultProfile": "{58ad8b0c-3ef8-5f4d-bc6f-13e4c00f2530}",

    "profiles": {
        "defaults": {
            "fontFace": "Consolas",
            "fontSize": 10,
            "colorScheme": "Minty",
            "cursorShape": "filledBox"
        },
        "list": [
            {
                // Make changes here to the powershell.exe profile
                "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
                "name": "Windows PowerShell",
                "commandline": "powershell.exe",
                "hidden": false
            },
            {
                // Make changes here to the cmd.exe profile
                "guid": "{0caa0dad-35be-5f56-a8ff-afceeeaa6101}",
                "name": "cmd",
                "commandline": "cmd.exe",
                "hidden": false
            },
            {
                "guid": "{574e775e-4f2a-5b96-ac1e-a2962a402336}",
                "hidden": false,
                "name": "PowerShell Core",
                "source": "Windows.Terminal.PowershellCore"
            },
            {
                "guid": "{b453ae62-4e3d-5e58-b989-0a998ec441b8}",
                "hidden": false,
                "name": "Azure Cloud Shell",
                "source": "Windows.Terminal.Azure"
            },
            {
                "guid": "{58ad8b0c-3ef8-5f4d-bc6f-13e4c00f2530}",
                "hidden": false,
                "name": "Debian",
                "source": "Windows.Terminal.Wsl",
                "startingDirectory": "\\\\wsl$\\Debian\\home\\restelli",
                "useAcrylic": false
            }
        ]
    },

    // Add custom color schemes to this array
    "schemes": [
        {
            "name": "Minty",
            "background": "#181818",
            "foreground": "#CCCCCC",
            "black":"#2E3436",
            "red":"#661818",
            "green":"#065E3C",
            "yellow":"#727208",
            "blue": "#123964",
            "purple":"#5E1F5E",
            "cyan":"#085466",
            "white":"#707070",
            "brightBlack":"#666666",
            "brightRed":"#CD3131",
            "brightGreen":"#0DBC79",
            "brightYellow":"#FCE94F",
            "brightBlue":"#328EEA",
            "brightPurple": "#BC3FBC",
            "brightCyan":"#11A8CD",
            "brightWhite":"#E5E5E5"
        }
    ],

    // Add any keybinding overrides to this array.
    // To unbind a default keybinding, set the command to "unbound"
    "keybindings": [
        { "command": "scrollUpPage", "keys": [ "shift+pgup" ] },
        { "command": "scrollDownPage", "keys": [ "shift+pgdn" ] }
    ]
}
```
