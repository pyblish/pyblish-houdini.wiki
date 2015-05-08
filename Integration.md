This page will walk you through integrating Pyblish with SideFx Houdini.

<br>
<br>
<br>

### Prerequisities

Make sure you have installed Pyblish before continuing.

- See [Installing Pyblish](https://github.com/pyblish/pyblish/wiki/Installation)

<br>
<br>
<br>

### Introduction

The integration comes in the form of a menu-item called *"Publish"*.

![image](https://cloud.githubusercontent.com/assets/2152766/7269248/0b9d7b06-e8ca-11e4-87b6-9f0cefde04c3.png)

Once clicked, it will display a Pyblish graphical user interface.

<br>
<br>
<br>

### Installation

Ensure Pyblish for Houdini is on your `PYTHONPATH` and run this within Houdini.

```python
import pyblish_houdini
pyblish_houdini.setup()
```

You can then show the Pyblish graphical user interface by calling `show()`.

```python
pyblish_houdini.show()
```

<br>
<br>
<br>

### Persistence

Coming soon, see [here](https://github.com/pyblish/pyblish-houdini/pull/1#issuecomment-100195658).

<Milan, could you fill this in? Use this for reference: https://github.com/pyblish/pyblish-maya/wiki/Integration>