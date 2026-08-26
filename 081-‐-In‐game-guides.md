![Images/guide.png](Images/guide.png)

Guides (`guide.json`) allow the player to access in-game information while playing.

The original intention was to be able to show things that would be normally additions to a cabinet, such as game
instruction pages or character move lists printed on the cabinet POP or similar.

# Installing guides

1. Create a folder named `AppEx` depending on the game type.
    * If it is an APM game (game.bat inside the App folder), place `AppEx` inside the App folder.
    * If it is a non-APM game (game.bat inside the game directory itself, next to `app.json`/`icon.png` etc.), place
      `AppEx` next to `app.json`
2. Place all guide files in this directory. Don't forget to extract the archive (if any).
3. After starting the game, touch "MORE", then "Game Guide".

* "<<" and ">>" navigate between pages. Cancel closes the guide.
* The guide will automatically close after 30 seconds of no interaction. Touch "Pin" to prevent this.

# Writing guides

## With GameGuideEditor

> [!IMPORTANT]
> The GameGuideEditor requires a font named "SEGA-NewRodinN B", which can be extracted from the game files with AssetStudio or other Unity tools.

The [release package](https://github.com/akechi-haruka/APMExtensions/releases) contains GameGuideEditor, a simple tool to create game guide files. Some features may be missing
from the editor.

> [!TIP]
> The page content can use [Unity Text Formatting](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/StyledText.html). It is not rendered yet in the preview.

![https://raw.githubusercontent.com/akechi-haruka/APMExtensions/refs/heads/master/Readme/Twvsfyc3LI.png](https://raw.githubusercontent.com/akechi-haruka/APMExtensions/refs/heads/master/Readme/Twvsfyc3LI.png)

## Manually

1. In the `AppEx` directory, create a file named `guide.json` with following content:

```json
{
  "width": 800,
  "height": 332,
  "pages": [
    {
      "title": "title message 1",
      "text": "page 1 content"
    },
    {
      "title": "title message 2",
      "file": "page2.txt"
    },
    {
      "title": "title message 3",
      "file": "logo.png",
      "align": "center",
      "content": {
        "align": "topleft",
        "buttons": [
          {
            "x": 0,
            "y": 0,
            "width": 200,
            "height": 40,
            "target": 1,
            "center": false,
            "text": "button name"
          }
        ]
      }
    }
  ]
}
```

* `width`: The width of the content area of the guide display window.
* `height`: The height of the content area of the guide display window.
* `pages`:
    * `title`: The title of the page, displayed in the top border.
    * `text`: The content of the page.
    * `file`: A file to display or render. May specify files in sub-directories. This can either be:
        * a `.txt` file: Displays the content from the specified text file, instead of the `text` setting.
        * any image file: Displays the specified image.
            * The image is stretched to the content area.
            * You can still use the `text` setting to also display text.
    * `align`: `center`(default), `left` or `right`; specifies the text alignment. `center` also centers the text
      vertically, the other options do not.
    * `content`:
        * `align`:
            * `topleft`(default): Will set the anchor of all content elements to the top-left corner (0,0 is the top
              left corner of the element).
            * `center`: Will set the anchor of all content elements to the center (0,0 is the center of the element).
        * `buttons`: Specify buttons that will move to different guide pages.
            * `x`: X position of the button.
            * `y`: Y position of the button.
            * `width`: Width of the button.
            * `height`: Height of the button.
            * `text`: Text displayed in the button.
            * `center`: Centers the button horizontally it's coordinates, based on it's width.
            * `target`: Target page number (First page is 1!) that this button links to.

> [!TIP]
> Both the `text` setting and external text files can
use [Unity Text Formatting](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/StyledText.html)