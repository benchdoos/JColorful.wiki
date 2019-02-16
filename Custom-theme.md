You can use default themes: `JColorful.EXTREMELY_BLACK` or `JColorful.DARK_GRAY`

Or if you want to make custom theme, you should create custom `MyTheme implements com.github.benchdoos.jcolorful.beans.Theme` or use `com.github.benchdoos.jcolorful.beans.ThemeImpl` with json formatter content.

If you use `com.github.benchdoos.jcolorful.beans.ThemeImpl` you should use formatted json, simple example: 
```
{
  "type": "jColorfulTheme",
  "name": "Test theme",
  "version": 1,
  "author": "Your name",
  "theme": [
    {
      "objectType": "common",
      "background": "#333333",
      "foreground": "#eeeeee"
    }
  ]
}
```
All described rows above are strongly necessary.

For `jColorfulTheme` version 1 colors should stored only in `hex` format (`#fff000`)

To see v.1 `jColorfulTheme` contract go here: [Contract V1](https://github.com/benchdoos/JColorful/wiki/jColorfulTheme-V1-Contract)