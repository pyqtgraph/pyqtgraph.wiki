# Road Map

## Near-term goals

* ImageItem automatic down-sampling and clipping to allow display of very-large images
* Stop using dynamic import system; static imports for most of the package and a plugin system for flowcharts

### ViewBox changes

* Make mouse behavior more customizable. Something like:
  `viewBox.setMouseAction(button='left', event='drag', action='pan', modifiers=[])`
* ViewBox should have better automatic handling of item bounds changes
  * could override GraphicsItem.prepareGeometryChange, but this leads to loops
* Auto-range should ignore items being dragged
* Auto-range should optionally result in major ticks placed at min/max

### LegendItem

* Easier to add/remove/hide/otherwise-manage items in the legend
* Better automatic sizing

### ColorMap

* HSV stops in gradient maps
* Integrate more fully with GradientEditor

### Documentation Updates

* Better coverage and examples of pg.multiprocess module
* Primer on building custom GraphicsItems, Widgets (use of keyPressEvent, mouse events, update)
* Better documentation on handling mouse input

### PlotData class

For better management of plot data across multiple graphics items.
(see PlotData.py)

## Long-term goals

### Pandas Backend Support

The pandas library supports having different libraries work as [plotting backends](https://pandas.pydata.org/docs/dev/development/extending.html#plotting-backends).  To have PyQtGraph work in this space, more plot types would need to be adopted, an exhaustive list can be seen [here](https://github.com/pandas-dev/pandas/blob/main/pandas/plotting/__init__.py#L1).

### Document Coordinate Systems

Support the ability to define, display, and export complete figures using physical units (mm, in, px).

* Need to remove most references to device coordinate system, define a document coordinate system

### GraphicsItem Style-Sheets

Work has started in [#1625](https://github.com/pyqtgraph/pyqtgraph/pull/1625)

### GPU Accelerated Plotting

Currently this is done with the use of OpenGL.  There are some other promising packages such as VisPy and QRhi, but their usage in PyQtGraph in its current form is not realistic, and may require a separate library.
