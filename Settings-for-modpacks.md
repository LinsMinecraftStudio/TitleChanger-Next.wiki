## **WARN: The features are only usable in 2.0.3+**

## Description
In TitleChanger-Next 2.0.3, 
there's a file named "resource_settings.json5" in the titlechanger folder 
(the folder is in the config folder)

Modpack creators can use TitleChanger-Next's special features to improve your modpack.

## Special features
* A update screen to notice users to update the modpack
* A welcome screen!

## How to set up?
In 2.0.3+, there's a new file named `resource_settings.json5`, it's used to store information about the modpack.

Here's the content:
```json5
{
	"modpackName": "Example Modpack",
	"modpackVersion": "1.0.0",
	// Only usable in modrinth
	"checkUpdates": false,
	// The project ID of the modpack in modrinth
	"modrinthProjectId": "rk1yyL71",
	"enableWelcomeScreen": true
}
```

The `modpackName` and `modpackVersion` is used to store the name and the version of the modpack.  
You can use `%modpackName%` and `%modpackVersion%` to get them (also usable in window title).

### Update checker
The `checkUpdates` is used to enable/disable the update checker.  
**Note: you should enter your modrinth project id in the `modrinthProjectId` field before using it.**  
  
Here's the picture of the notice screen:
  
![44ce2050-1ff2-4bea-9dc9-985cb97cd33d](https://github.com/user-attachments/assets/b0a41ac0-f14f-4719-853e-224021601b16)

Users can choose `Yes` or `No`, of course, they can choose `Never show this again`.

### Welcome Screen
Sounds similar? Yes, I copied it and improved it in TitleChanger Next.
  
Someone may say `You just a copier with no idea!`, well, I don't care. 

Here's the picture of welcome screen:  
![7bd791b8-d6b1-4b13-ab31-3e2e58bc62c5](https://github.com/user-attachments/assets/93ea66c6-d585-4ceb-9814-235b92cbad0e)

Everything that welcome text can show is in the example welcome text.
**Learn to use!**

Example welcome_text.txt:
```
[TITLE] Welcome to %modpackName%
Here's the welcome screen made by TitleChanger.
Now TitleChanger isn't only a title changer.

You can edit the screen text from "./config/titlechanger/welcome/welcome_screen.txt".
You can open the folder that stores welcome text <here;file://config/titlechanger/welcome>

Multi language support?
You can create another welcome text file like welcome_text_zh_CN.txt
So when the user switch to Chinese (Simplified),
it will show the text in welcome_text_zh_CN.txt
Fallback to the default welcome text if the corresponding file isn't exists.

It supports color codes:
- &0black
- &1dark blue
- &2dark green
- &3dark aqua
- &4rark red
- &5dark purple
- &6gold
- &7gray
- &8dark gray
- &9blue
- &agreen
- &baqua
- &cred
- &dlight purple
- &eyellow
- &fwhite (Actually colorized)
- &lbold
- &nunderlined
- &oitalic
- &mstrikethrough
- &kobfuscated &r(obfuscated)
- &rreset

You can combine the color codes:
&a&mGreen and Strikethrough
&b&nAqua and underline

[h1] This is a header with level 1
A text here

[h2] This is a header with level 2
Another text

[h3] This is a header with level 3
Text here too

Here's a clickable link
https://modrinth.com/mod/titlechanger-next

You can also click the link <here;https://modrinth.com/mod/titlechanger-next>
```