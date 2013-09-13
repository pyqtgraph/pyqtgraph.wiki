List of new features and reorganization planned for the future, near or far.

Near-term goals
===============

ViewBox overhaul [v0.9.8]
-------------------------

* Fix combination of locked aspect, linked views, and resizing
* Deferred auto-range


ColorMap
--------

* Generic colormap class supporting any arbitrary mapping, provides LUT functionality for any maps
* HSV stops in gradient maps
* Integrate more fully with GradientEditor





Long-term goals
===============


Document Coordinate Systems
---------------------------

Support the ability to define, display, and export complete figures using physical units (mm, in, px). 

* Need to remove most references to device coordinate system, define a document coordinate system


GraphicsItem stylesheets
------------------------

Better handling of common style options across all graphicsitems.


GPU Accelerated plotting
------------------------

Current plan is to embed vispy once it is ready! Many possible ways to move forward on this:

* Make GraphicsItems drawable in opengl viewport.
* Use QGraphicsView+QGLWidget with custom GL drawing for graphicsitems.
* Switch to vispy entirely and phase out QGraphicsView code over a decade or so.


