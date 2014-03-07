# Documentation TODO list

## Pete's ideas and suggestins
Getting the documentation correct, and practical is a fine art. Its a cross between the actual documentation from the classes and code vs he guides, directions, for users at every level, from mundane and essential to expert level tips in one liners.

### Sphinx
This project uses, like many other Sphinx to generate the documentation. 

Sphinx has two parts, the plain.rst docs and the autodoc. autodoc both loads the python class for introspectiona and also parses before assembling then writing out.

It's a case of creating the conf.py, installing plugins, tweaking theme and off it goes anywhere.. eg on ReadTheDocs or pypy with make html 

In Our case this is completely off topic, as the virtual machines for compilation do not have PyQt installed as its headless. This means all documentation needs to be compiled on a workstation with stuff isntalled to actually compile.

This does have it advantages, in that stuff can be done in a different way.


# problems...

## autodoc namespace 
sphinx loads files when it gen docs.. (autodoc)
so this has problems with for example importing everywthing into root space..
eg
from .widgets.PathButton import * 
means that its
b = pg.PathButton()
vs
b = pg.widgets.PathButton.PathButton()

This causes problem with autodoc, as both can be documented, but the source for the root cannt be linked to as sphinx cannot map to the file (silly init)

So we need to decide how to tackle that issue.. 

## 