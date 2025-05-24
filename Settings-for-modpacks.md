## Overview
TitleChanger-Next version 2.0.3 introduces several new features to help modpack creators enhance user experience.  
By editing a `resource_settings.json5` file in the configuration folder, you can enable features like update checking and welcome screens.

## Configuration

### Basic Setup
Add/Edit `resource_settings.json5` file in the `titlechanger` folder (located in the config directory) with the following example content:

```json5
{
	"modpackName": "Your Modpack Name",
	"modpackVersion": "1.0.0",
	"checkUpdates": true,
	"modrinthProjectId": "Your Modrinth Project ID",
	"enableWelcomeScreen": true
}
```

### Available Variables
- `%modpackName%` - Modpack name
- `%modpackVersion%` - Modpack version
- These variables can be used in window titles and welcome text

## Feature Details

### 1. Update Checker
![Update Notification Screenshot](https://github.com/user-attachments/assets/b0a41ac0-f14f-4719-853e-224021601b16)

**Configuration Options:**
- `checkUpdates`: Enable/disable update checking (Modrinth only)
- `modrinthProjectId`: You must provide your Modrinth project ID before using this feature

**Features:**
- Shows update notification when new version is detected
- Users can choose "Yes", "No", or "Never show again"

### 2. Welcome Screen
![Welcome Screen Screenshot](https://github.com/user-attachments/assets/93ea66c6-d585-4ceb-9814-235b92cbad0e)

**Configuration Options:**
- `enableWelcomeScreen`: Enable/disable welcome screen

**Welcome Text Features:**
- File location: `./config/titlechanger/welcome/welcome_screen.txt`
- Supports multiple languages (e.g. `welcome_text_zh_cn.txt` for Simplified Chinese)
- Rich text formatting options

## Welcome Text Formatting Guide

### Basic Structure
```
[TITLE] Welcome Title
Welcome text content goes here...
```

### Text Formatting
Supports Minecraft-style color codes:
- `&aGreen text` - Shows green text
- `&lBold text` - Shows bold text
- `&nUnderlined text` - Adds underline
- Can be combined: `&a&lGreen bold text`

Complete color codes:
- `&0`Black `&1`Dark Blue `&2`Dark Green `&3`Dark Aqua `&4`Dark Red
- `&5`Purple `&6`Gold `&7`Gray `&8`Dark Gray
- `&9`Blue `&a`Green `&b`Aqua `&c`Red
- `&d`Pink `&e`Yellow `&f`White

### Heading Levels
```
[h1] Level 1 Heading
[h2] Level 2 Heading
[h3] Level 3 Heading
```

### Link Features
- Direct URL: `https://modrinth.com/mod/titlechanger-next`
- Clickable text: `<Click here;https://modrinth.com/mod/titlechanger-next>`
- Open folder: `<Here;file://config/titlechanger/welcome>`