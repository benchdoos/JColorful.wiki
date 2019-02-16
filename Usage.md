Usage of JColorful library is pretty simple:

```
JColorful colorful = new JColorful(DefaultThemes.EXTREMELY_BLACK); //you can use default or create own one
TestWindow testWindow = new TestWindow();
colorful.colorize(testWindow); // any Component
testWindow.setVisible(true);
```

There are some features that should be called before UI creation `colorful.colorizeGlobal()`, they are called like:
```
...
colorful.colorizeGlobal(); //<- here it is (optional)
TestWindow testWindow = new TestWindow();
...
```
But pay attention: this colorizes whole project, because it uses `javax.swing.UIManager` class.

List of such elements (will be here).

