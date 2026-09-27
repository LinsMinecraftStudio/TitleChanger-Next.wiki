> [!IMPORTANT]
> Starting with TitleChanger-Next 2.3.0, the welcome screen uses Markdown.  
> The legacy format used by earlier versions may no longer render correctly and must be migrated manually.

# Welcome Screen Configuration

The welcome screen configuration files are located in:

```text
config/titlechanger/welcome/
```

The default language file is:

```text
config/titlechanger/welcome/welcome_text.txt
```

TitleChanger automatically creates the default file when it does not exist.

## Basic Structure

Use `[TITLE]` to set the welcome screen title:

```markdown
[TITLE] Welcome to the Modpack

This is the welcome screen content.
```

`[TITLE]` must appear on the first line of the file. A space is required after the marker:

```text
[TITLE] Title text
```

If `[TITLE]` is omitted, the welcome screen title will be empty.

Both the title and body support TitleChanger placeholders:

```markdown
[TITLE] Welcome to %modpackName%

Modpack version: %modpackVersion%
TitleChanger version: %modver:titlechanger%
Minecraft version: %mcver%
```

# Markdown Formatting

## Text Styles

Common Markdown text styles are supported:

```markdown
*Italic text*
**Bold text**
***Bold italic text***
~~Strikethrough text~~
`Inline code`
```

| Syntax | Result |
| --- | --- |
| `*text*` | Italic |
| `**text**` | Bold |
| `***text***` | Bold italic |
| `~~text~~` | Strikethrough |
| `` `text` `` | Inline code |

Use a backslash to escape Markdown characters:

```markdown
\*This text is not italic\*
```

## Minecraft Formatting Codes

Minecraft formatting codes beginning with `&` are supported:

```markdown
&aGreen text
&lBold text
&nUnderlined text
&a&lBold green text
&rReset formatting
```

### Color Codes

| Code | Color | Code | Color |
| --- | --- | --- | --- |
| `&0` | Black | `&8` | Dark gray |
| `&1` | Dark blue | `&9` | Blue |
| `&2` | Dark green | `&a` | Green |
| `&3` | Dark aqua | `&b` | Aqua |
| `&4` | Dark red | `&c` | Red |
| `&5` | Dark purple | `&d` | Light purple |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Gray | `&f` | White |

### Style Codes

| Code | Result |
| --- | --- |
| `&k` | Obfuscated text |
| `&l` | Bold |
| `&m` | Strikethrough |
| `&n` | Underline |
| `&o` | Italic |
| `&r` | Reset color and formatting |

Colors and styles can be combined:

```markdown
&6&lBold gold text
&b&nUnderlined aqua text
```

The `§` character is also supported, but `&` is recommended in configuration files.

## Gradient Colors

TitleChanger provides a custom gradient tag:

```markdown
<gradient=#ff5f6d,#ffc371>Gradient text</gradient>
```

Syntax:

```text
<gradient=start color,end color>Text</gradient>
```

Colors must use six-digit hexadecimal RGB values:

```markdown
<gradient=#36d1dc,#5b86e5>Blue gradient text</gradient>
```

Gradient tags can be combined with Markdown formatting:

```markdown
**<gradient=#ff5f6d,#ffc371>Bold gradient text</gradient>**
```

## Headings

Markdown headings are supported:

```markdown
# Level 1 heading
## Level 2 heading
### Level 3 heading
```

Keep a space between the `#` characters and the heading text.

## Text Alignment

TitleChanger provides custom tags for left, center, and right alignment:

```markdown
<left>Left-aligned text</left>

<center>Centered text</center>

<right>Right-aligned text</right>
```

Alignment tags can be combined with Markdown, Minecraft formatting codes, and gradients:

```markdown
<center>**Centered bold text**</center>

<right>&eRight-aligned yellow text</right>

<center><gradient=#ff5f6d,#ffc371>Centered gradient text</gradient></center>
```

Each alignment tag should normally occupy its own line.

## Links

### Automatic Links

Wrap a URL in angle brackets:

```markdown
<https://modrinth.com/mod/titlechanger-next>
```

### Custom Link Text

```markdown
[Visit the TitleChanger page](https://modrinth.com/mod/titlechanger-next)
```

### Opening Local Files or Directories

```markdown
[Open the welcome directory](file://config/titlechanger/welcome)
```

Relative paths are resolved from the current Minecraft game directory.

For example, if the game directory is:

```text
.minecraft/versions/ExamplePack/
```

then:

```markdown
[Open the image directory](file://config/titlechanger/images)
```

points to:

```text
.minecraft/versions/ExamplePack/config/titlechanger/images
```

Absolute paths are also supported:

```markdown
[Open a file](file:///C:/Minecraft/config/titlechanger/example.txt)
```

> [!NOTE]
> Minecraft may display a security confirmation before opening external links or local files.

## Images

Use standard Markdown image syntax:

```markdown
![Alternative text](image location)
```

### Local Images

If an image is stored at:

```text
config/titlechanger/images/banner.png
```

reference it with:

```markdown
![Welcome banner](config/titlechanger/images/banner.png)
```

The `file:` form is also supported:

```markdown
![Welcome banner](file://config/titlechanger/images/banner.png)
```

Relative paths are resolved from the current Minecraft game directory, so other files inside that directory can also be referenced:

```markdown
![Icon](config/titlechanger/icons/icon.png)
![Resource pack image](resourcepacks/example/pack.png)
```

Absolute paths are supported:

```markdown
![Local image](file:///C:/Minecraft/images/banner.png)
```

### Remote Images

```markdown
![Remote image](https://example.com/banner.png)
```

Remote images are downloaded asynchronously. The server must provide a directly accessible image URL.

Images wider than the welcome screen content area are automatically scaled down while preserving their aspect ratio. Smaller images are not enlarged.

Adjacent images have a `5px` vertical gap.

PNG images with reasonable file sizes are recommended to avoid long loading times.

## Lists

### Unordered Lists

```markdown
- First item
- Second item
- Third item
```

Nested lists are also supported:

```markdown
- First item
  - Nested item
  - Another nested item
- Second item
```

### Ordered Lists

```markdown
1. First item
2. Second item
3. Third item
```

List items may contain other formatting:

```markdown
- **Bold item**
- &aGreen item
- [Clickable item](https://example.com)
```

## Block Quotes

Use `>` to create a block quote:

```markdown
> This is a block quote.
```

Text formatting can be used inside block quotes:

```markdown
> **This is a bold block quote.**
```

## Horizontal Rules

Use three or more hyphens:

```markdown
---
```

## Tables

GitHub Flavored Markdown tables are supported:

```markdown
| Name | Value |
| --- | --- |
| Modpack | %modpackName% |
| Version | %modpackVersion% |
```

Markdown formatting can be used in table cells:

```markdown
| **Item** | **Status** |
| --- | --- |
| Welcome screen | Enabled |
| Markdown | Supported |
```

Column widths are calculated from the longest cell in each column. Avoid tables with too many columns or extremely long content, as they may exceed the welcome screen content area.

## Code Blocks

Use three backticks to create a code block:
````markdown
```java
class Example {
    public static void main(String[] args) {
        System.out.println("Hello!");
    }
}
```
````

A language name may be included, but the welcome screen currently does not provide language-specific syntax highlighting.

A plain code block can be written as:
````markdown
```
This is code or preformatted text.
```
````

Code blocks use equal padding above and below their content.

Examples:

```
[TITLE] Welcome to %modpackName%

Modpack version: %modpackVersion%
Minecraft version: %mcver%
TitleChanger version: %modver:titlechanger%
```

Placeholder API placeholders are also processed when the corresponding integration is installed.

# Language Support

The welcome screen can load different files based on the selected Minecraft language.

Default file:

```text
config/titlechanger/welcome/welcome_text.txt
```

Simplified Chinese:

```text
config/titlechanger/welcome/welcome_text_zh_cn.txt
```

Traditional Chinese:

```text
config/titlechanger/welcome/welcome_text_zh_tw.txt
```

Other languages use their corresponding Minecraft language codes:

```text
welcome_text_ja_jp.txt
welcome_text_de_de.txt
welcome_text_fr_fr.txt
```

When a localized file does not exist, TitleChanger falls back to `welcome_text.txt`.

Each localized file may define its own title:

```markdown
[TITLE] Welcome to the Modpack

This is the English welcome text.
```

# Complete Example

````markdown
[TITLE] Welcome to %modpackName%

<center><gradient=#ff5f6d,#ffc371>Welcome to the Modpack</gradient></center>

![Modpack banner](config/titlechanger/images/banner.png)

## Before You Begin

Welcome to **%modpackName%**.

Modpack version: `%modpackVersion%`

Minecraft version: `%mcver%`

TitleChanger version: `%modver:titlechanger%`

> Please read the modpack instructions before starting the game.

### Important Notes

- &aCheck your game settings
- &eAllocate enough memory
- &cDo not delete configuration files without understanding their purpose
- [Visit the project page](https://modrinth.com/mod/titlechanger-next)

### Useful Links

| Name | Link |
| --- | --- |
| Project page | [Open](https://modrinth.com/mod/titlechanger-next) |
| Configuration directory | [Open](file://config/titlechanger) |

```text
Enjoy the game!
```

<center>**Click “Done” to continue**</center>
````

# Notes

- Welcome files should use UTF-8 encoding.
- `[TITLE]` must be placed on the first line.
- A space is required after the `[TITLE]` marker.
- Relative local paths are resolved from the current Minecraft game directory.
- Remote images require a valid direct HTTP or HTTPS image URL.
- Oversized images are scaled down proportionally, while smaller images are not enlarged.
- Standard HTML is not rendered. Only TitleChanger's custom `<gradient>`, `<left>`, `<center>`, and `<right>` tags are supported.
- Clicking the welcome screen's **Done** button disables the welcome screen according to the mod's current configuration behavior.