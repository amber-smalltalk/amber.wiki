# List of deprecated stuff

### amber.GlobalFoo

One can still access a smalltalk global Foo with `amber.Foo` in loader callback. The right way is to use `amber.globals.Foo`.

### smalltalk / globals / _st in inlineJS methods

New names should be used: `smalltalk`->`$vm`, `globals`->`$globals`, `_st`->`$recv`.

----
This list is work in progress. Add a deprecation which is still missing in it.
