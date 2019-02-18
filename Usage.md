First things first - add maven dependency to pom `dependencies` section:

```
<dependency>
  <groupId>com.github.benchdoos</groupId>
  <artifactId>JColorful</artifactId>
  <version>1.0.2</version> <!--Check out if there is a new version - https://search.maven.org/search?q=a:JColorful-->
</dependency>
```

Or if you are not using project management and comprehension tools - go to [releases](https://github.com/benchdoos/JColorful/releases/latest) and download needed jars.


Usage of JColorful library is pretty simple:

```
JColorful colorful = new JColorful(JColorful.EXTREMELY_BLACK); //you can use default theme or create own one
TestWindow testWindow = new TestWindow(); //Your `java.awt.Component`
colorful.colorize(testWindow); //This colorizes your component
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

List of such elements: [here](https://github.com/benchdoos/JColorful/wiki/Elements,-colored-by-UIManager).

