Required Amber version: `>= 0.12.0`

To wrap JS constructors, you can do the following:

```
MyClass class >> initialize
    self javascriptConstructor: aJavaScriptFunction
```

More details can be found in `Behavior >> javascriptConstructor:` and `smalltalk.setClassConstructor` in the file `boot.js`.


See also [https://github.com/amber-smalltalk/amber/wiki/Call-javascript-constructors-with-arguments]