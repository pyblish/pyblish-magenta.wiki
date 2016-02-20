##### Install the dependencies

Pyblish Magenta has a dependency on `cquery` so be sure to install that.

```batch
pip install cquery
```

##### Add Pyblish Magenta to your `PYTHONPATH`

Python must be able to find Pyblish Magenta, so ensure it's on its path.
For example:

```batch
set PYTHONPATH=%PYTHONPATH%;C:\path\to\magenta
```

##### Register the plug-ins

```python
import pyblish_magenta
pyblish_magenta.setup()
```

##### Start publishing

Your Pyblish Magenta installation is ready to go. Happy Pyblishing!
