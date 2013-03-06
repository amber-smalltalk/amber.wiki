One of the proposals for revised loading/committing infrastructure API:

For the simplest case, it should work more or less backward-compatible:
```javascript
loadAmber({
  packages: ['MyProject-Model', 'MyProject-View'],
  ready: function () { /* ... */ }
});
```
This loads `js/MyProject-Model.js` and `js/MyProject-View.js`, in that order; relative to the page.
When committing, it saves `.js` files to previous paths and `.st` files to `st/MyProject-Model.st` etc.

The previous statement is equivalent to:
```javascript
loadAmber({
  deploy: false, // default
  localRepo: { path: 'js/', sourcePath: 'st/' }, // default
  packages: ['MyProject-Model', 'MyProject-View'],
  ready: function () { /* ... */ }
});
```
But now you can see the defaults that are involved in the process.

*Note*: The `.st` saving path may be different in the default `localRepo`; the point is, it is in par with "the default way", that is, the way how amber core lays out their `.js` and `.st` files. Now it is `js/` for JavaScript files and `st/` for Smalltalk files.

The idea of "repo"s is to be able to define some locations that hold one or more packages, knowing where to find/store JavaScript files and where to find/store Smalltalk files (eventually also whether not to bother to store, since the repo is read-only).

To show loader statement with explicit use of repos:
```javascript
loadAmber({
  repos: {
    foo: 'http://cdn.foo.com/amber/',
    bar: { path: '//www.myproject.com/js/barmodule/', sourcePath: '//www.myproject.com/src/barmodule/' }
  },
  packages: ['bar#Boot', 'MyProject-Model', 'foo#MyHelper', 'MyProject-View', 'bar#Worker', '#Canvas-Extras'],
  ready: function () { /* ... */ }
});
```
The `#` character delimites the repo: if you don't include any repo in the package name, `localRepo` is used; if you include the repo, one of the `repos` is used; and if you include empty one (as in `'#Canvas-Extras'` in the above example), you ask for the package from the amber core itself.

You define repo as `{ path: '...some path.../', sourcePath: '...possibly another path.../' }`. Compiled JavaScript packages are loaded from `path`, Smalltalk files are committed to `sourcePath`. The idea is, source code that is now embedded in (non-deploy) JavaScript files could be removed, and IDE will load the Smalltalk files. In the second step, this can remove distinct `.deploy.js` and `.js` files - JavaScript files will contain enough to run, and metainformation for working in IDE could be derived from Smalltalk source.

You can omit `sourcePath`, in which case it is assumed to be same as `path`. In this case, you can shortcut repo definition to the `path` string itself, which is the case of `foo` repo from the example above.

You can, of course, explicitly define`localRepo` in the loader options as well, if the default one does not suit your needs.

That's basically it.

*Backward compatibility note*: For compatibility, the new loader can hohour packageHome/prefix as well, modifiying default `localRepo` according to it.