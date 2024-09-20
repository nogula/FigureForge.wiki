Plugins can be used outside of FigureForge such as in scripts or other Python projects. For instance:
```Python
import FigureForge as FF
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([1, 2, 3, 4], [1, 4, 2, 3], color="b")

FF.plugins.set_spine_bounds(ax)
FF.plugins.toggle_spines(ax)
plt.show()
```
All plugins in your plugins directory will be imported, even custom ones that you make. However, due to limitations of dynamic imports, only built-in plugins will be available to IntelliSense.

The `run()` method from each plugin class is imported as the name of the Python file containing the plugin. So for instance, a Python file called `change_colors.py` which has a plugin class called `MyPlugin` will be accessible as `FigureForge.plugins.change_colors()`.

Dialogs and other Qt components are still available when the plugins are imported via script. So if your plugin displays a popup window, it will still be shown when used in a script.

