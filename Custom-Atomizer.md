If you don't like how `DefaultAtomizer `is working, you can create and use your own one.

All you need - is to create new `MyAtomizer implements Atomizer` or realize provided interface `com.github.benchdoos.jcolorful.core.Atomizer` and set it to JColorful as an argument:

```
JColorful jc = new JColorful(new Atomizer() {
    @Override
    public void colorize(Component component) {
        //colorize component here 
        component.setBackground(Color.BLACK); //better to use theme, to make it more flexible
        component.setForeground(Color.WHITE); //better to use theme, to make it more flexible
    }

    @Override
    public void colorizeGlobal() {
        //colorize UIManager here
    }

    @Override
    public Theme getTheme() {
        return null; // return theme!
    }
});

jc.colorizeGlobal();
jc.colorize(testWindow);

SwingUtilities.invokeLater(() -> testWindow.setVisible(true));
```