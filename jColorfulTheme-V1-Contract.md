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
