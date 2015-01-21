### How do I install the latest Amber version?

'Latest' often means the 'latest stable'. If this is the case go for

      npm -g install amber-cli

If you mean really the prereleases, 

      npm -g install amber-cli@bleedingedge 

should install the last prerelease (but not the stable version even if it is newer).

Use `npm info amber-cli` to find out which version is latest and which one is bleedingedge, if you are unsure.

### What version is the amber website running?


1.    Open IDE at http://amber-lang.net/

2.    Navigate to packages Kernel-Infrastructure

3.    Have a look at   ``SmalltalkImage version``

Source: [#51](https://github.com/amber-smalltalk/amber-documentation/issues/51)


### How do I add another package in version 0.13 (legacy IDE)?

- Click on any class
- In the code browser pane change the code to

```st
    Object subclass: #SomeNewClass
        instanceVariableNames: ''
        package: 'Myapp-NewPackage'
```

- Click on *Save*
- **Select** the package *Myapp-NewPackage*
- Click on *Commit*
- Edit ``deploy.js`` if this is package with production code (or ``devel.js`` if this package contains tests or other non-production code) to include the new package ``'amber-myapp/Myapp-NewPackage'``
- Run ``grunt devel``
- Reload localhost:4000
- The new package *Myapp-NewPackage* shows up in the Browser.

Example of the new ``deploy.js`` file:

```js
    define([
        'amber/deploy',
        // --- packages to be deployed begin here ---
        'amber-myapp/Myapp',
        'amber-myapp/Myapp-Data'
        // --- packages to be deployed end here ---
    ], function (amber) {
        return amber;
    });
```

_Note: Helios version should be added here as well._

### How do I extend core classes?

If you wish to extend core Amber classes with extra methods, and commit those changes without overwriting the `Kernel-Objects.js` file (for example), you must set a "Method Protocol" for the method and enter the protocol of "*MyPackage" where "MyPackage" is the package you want to commit that method to. This is exactly like "class extensions" in Monticello in Pharo/Squeak etc and makes sure that the method belongs in the MyPackage package and not in the package of the extended class.

![The Method Protocol drop-down](http://strongspace.com/rtyler/public/method-selector.png)

### How to insert raw html?

You have to use JQuery for doing that:

```st
html p asJQuery html: '<p>hello world</p>'
```

### How can I insert link in the produced html?
Following the Seaside convention:

```st
    html p with: [
        html a
            href: 'http://www.google.fr';
            with: 'Google' ]
````

### How can I fire and receive events?

Events are fired and consumed in Amber via the "Announcements" system. To use announcements, first you need an instance of Announcer. There is already a `SystemAnnouncer` for example, which  can be obtained through:

```st
    announcerInstance := SystemAnnouncer current
```

You can also create your own single instance of `Announcer` or a subclass of it.

Then you need a class for each announcement (see `SystemAnnouncement` and subclasses).
Announcement classes don't necessarily need any methods.

Sending announcements is as easy as:

```st
    announcerInstance announce: AnnouncementClass new
```

For receiving announcements you have to register a callback for the desired announcement class like the following:

```st
    announcerInstance on: AnnouncementClass do: [:announcement | "do something when announcement occurs"]
```

### How can I access Smalltalk instance variables in inline JavaScript?

All Smalltalk instance variables can be accessed as JavaScript properties by adding an `@` sign in front of their name. For example, to access the `counter` variable of class `Counter` you would do the following:

```st
    Counter>>assignTwo
        < self[ "@counter" ] = 2; >
```

###  I have an error "Commit failed... "

I have an error `Commit failed for namespace "test_amber". Do you want to commit to another path?`

Directory (\new_test\src\) exists. In the directory there are two files (AmberTest.st & AmberTest.js) created by the wizard initialization (amber init).

**Answer**: Make sure you have started `amber serve` from **within** the project directory or in case you did that if it is still running.

**Note**:  Dots are not allowed in the namespace.


### How do I get the text value of an input field?

Assuming I have a field with an id of #field1, how do I get the text value of it?

Answer:

   '#field1' asJQuery val

Note:

All Javascript methods in jQuery are available to you this way.

Multi parameter functions are then mapped like:

    aQuery.sampleFunc (a,b,c);

    aQuery sampleFunc: a and: b and: c.

The ``and:`` can be whatever. The only thing that matters is the first part of the keyword selector which has to match the function name.


### What is the receiver object for a global function?


What would the receiver be in the case of a global JavaScript function like this?

    btoa(aValue)

Answer in Amber Smalltalk:

     btoa value: aValue

more see https://github.com/amber-smalltalk/amber/wiki/From-smalltalk-to-javascript-and-back


### I am integrating a JavaScript library and I need to add it's *.amd.json file, what should I use as path there?


1. each library needs its own ``local.amd.json`` file in the root directory of the library.
2. the path used in ``local.amd.json`` is relative to the library directory. Every single mapping is always resolved from the directory of the library.
3. the *.amd.json files are used by ``grunt devel`` to construct a ``config.js`` file.
4. some libraries do not provide a ``local.amd.json``. In that case you have to provide an ``*.amd.json`` file named ``librarydirectoryname.amd.json`` and keep it in the root directory of your project, the project which uses the library. But the path to be used is still relative to the library directory as it would be in a ``local.amd.json`` file.

Some examples of *.amd.json files
- https://github.com/herby/amd-config-builder
- http://stackoverflow.com/questions/27374889/how-to-add-a-non-amber-library-with-bower-for-example-processing-js


### Why should I not refer to .min files in *.amd.json files?

`.min.js` files are already minified, thus not readable / debuggable. But you develop an app (or lib), and during development (set by `grunt devel`) it is much better to have all files in non-minified human-readable form. Once you want to deploy an app, you do `grunt deploy` which minifies every file your app uses, including libraries. So, in deployed form, you don't lose the minifier advantage.

Source: [47](https://github.com/amber-smalltalk/amber-documentation/issues/47)


