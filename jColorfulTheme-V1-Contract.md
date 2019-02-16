Theme should be json formatted content.

Minimum json should look like this, and have such colums: 
```
{
  "type": "jColorfulTheme",
  "name": "Test theme", //can be changed
  "version": 1,
  "author": "Your name", //can be changed
  "theme": [ 
    {
      "objectType": "common", //can not be gone, minimum must-have theme info
      "background": "#333333", 
      "foreground": "#eeeeee"
    }
  ]
}
```
**If you use code from here, don't forget to remove comments!**

Theme should provide information about: `type`, `name` of the theme, `version` of the theme, `author` author of the theme,
and `theme` - its color paramethers.

`theme` **MUST HAVE:**

`"objectType": "common"` with its minimum paramethers: `"background"` and `"foreground"` colors.

Colors should be stored in `HEX` format.



`theme` **CAN HAVE:**

Supported `"objectType"` are (with examples):
```
{
  "objectType": "JProgressBar",
  "background": "#6D6D6D",
  "foreground": "#5F5F5F",
  "string": { //can be removed
    "background": "#5F5F5F",
    "foreground": "#C7C7C7"
  }
}
```

```
{
  "objectType": "JTextComponent",
  "background": "#454545",
  "foreground": "#ffffff",
  "caret": "#ffffff", //can be removed
  "selection": "#9F9F9F" //can be removed
}
```
```
{
  "objectType": "JButton",
  "background": "#171717",
  "foreground": "#eeeeee"
}
```

```
{
  "objectType": "JTable",
  "head": { //can be removed
    "background": "#171717",
    "foreground": "#ffffff"
  },
  "row": { //can be removed
    "background": "#777777",
    "foreground": "#ffffff"
  },
  "editor": { //can be removed
    "background": "#E2E2E2",
    "foreground": "#000000"
  }
}
```

```
{
  "objectType": "JTabbedPane",
  "background": "#454545",
  "foreground": "#ffffff",
  "tab": { //can be removed
  "background": "#3B3B3B",
  "foreground": "#A8A8A8"
  },
  "activeTab": { //can be removed
    "background": "#000000",
    "foreground": "#BCBCBC"
  }
}

```

To have understand the whole viewing of the v1 contract, you can use `JColorful.EXTREMELY_DARK` theme json example:

```
{
  "type": "jColorfulTheme",
  "name": "Dark Gray",
  "version": 1,
  "author": "Eugene Zrazhevsky",
  "theme": [
    {
      "objectType": "common",
      "background": "#333333",
      "foreground": "#eeeeee"
    },
    {
      "objectType": "JProgressBar",
      "background": "#6D6D6D",
      "foreground": "#5F5F5F",
      "string": {
        "background": "#5F5F5F",
        "foreground": "#C7C7C7"
      }
    },
    {
      "objectType": "JTextComponent",
      "background": "#454545",
      "foreground": "#ffffff",
      "caret": "#ffffff",
      "selection": "#9F9F9F"
    },
    {
      "objectType": "JButton",
      "background": "#171717",
      "foreground": "#eeeeee"
    },
    {
      "objectType": "JTable",
      "head": {
        "background": "#171717",
        "foreground": "#ffffff"
      },
      "row": {
        "background": "#777777",
        "foreground": "#ffffff"
      },
      "editor": {
        "background": "#E2E2E2",
        "foreground": "#000000"
      }
    },
    {
      "objectType": "JTabbedPane",
      "tab": {
        "background": "#3B3B3B",
        "foreground": "#A8A8A8"
      },
      "activeTab": {
        "background": "#000000",
        "foreground": "#BCBCBC"
      }
    }
  ]
}
```
