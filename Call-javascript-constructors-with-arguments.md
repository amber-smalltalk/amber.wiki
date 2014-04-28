Amber has the following methods which can be used to call JS constructors that take arguments:

* `BlockClosure>>#newValue:`
* `BlockClosure>>#newValue:value:`
* `BlockClosure>>#newValue:value:value:`

Examples:
```
new Foo();                // JS version 
Foo new.                  "Amber version" 

new Foo(1,2);             // JS version 
Foo newValue: 1 value: 2. "Amber version" 
```

This recipe was posted to the [Amber mailinglist](https://groups.google.com/forum/#!topic/amber-lang/gtvPdZDSItA) by Andy Bower.

[Literal notation](https://github.com/amber-smalltalk/amber/wiki/Literal-notation) may be used for arguments.

More on [Smalltalk and JavaScript](https://github.com/amber-smalltalk/amber/wiki/From-smalltalk-to-javascript-and-back)