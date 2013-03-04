Inspired by #370, the ideas for new loader are summarized here.

## Usage

```javascript
loadAmber({
  deploy: true || false, // default: false
  packageHome: 'path/to/my-js-packages/', // default: ''
    // if packageHome is non-empty, it points to base location for JS packages
    // id packageHome is empty, there should be some default (it can be 'use amber core path',
    //   'use html base (as if it was `./`) or 'use html base machine root' (IIRC actual loader does this))
  packages: [ 'Foo', 'bar/Bar', '/quux/Quux', '//baz.com/Baz' ] // default: []
});
```

This loads relative `path/to/my-js-packages/Foo.js`, another relative `path/to/my-js-packages/bar/Bar.js`, absolute `/quux/Quux.js` and (nearly) full url `//baz.com/Baz.js` packages, in that order.

(there is a possibility to not have packageHome at all and always give full (relative to html base, absolute or url) paths to all packages)

## Working with `.st` files

The idea of #370 is that placement of source Smalltalk `.st` file should be derived from the load path of the `.js` package. In essence:
 - if you don't know, the default is '../st',
 - if you can, look for `manifest.json` in js package directory, and learn the path for `.st` from there.

There is one main use of `.st` files now - they are saved when you commit a package. At the moment, the source is embedded to `.js` files as well, so `.st` files are not used to load the sources; just to be able to read Smalltalk sources / diffs in VCSs and as an standard Smalltalk interchange format. Loader2 is trying to increase `.st` files availability so that in the future, it may be possible to leave source out of `.js` and load it from accompanying `.st`.

## Some deeper issues

For above to work, it is crucial that we know the load path for each of the packages. Therefore, in Loader2:
 - package `Foo-Bar` must, by default, be located in a file named `Foo-Bar.js`
 - packages _must_ be loaded only using `<script>` tags (old loader may have used jQuery's `getScript`; in modern browsers `<script>` tags aren't loaded any slower, because load itself is parallelized, only execution is serialized)
 - `Package >> filename` returns the file from where the package was loaded; from the above it is clear that by default it returns package name with '.js' appended. There are cases when package resides in differently named file (for example, concatting); in that case, appropriate command should be added to that file that overrides the default and `Package >> filename` can return correct filename.
 - Loading path of the package can be found by looking over all the `<script>` tags' `src` attributes on the page; primarily in loader interval (between `amber-path/boot.js` and `amber-path/init.js`).

## Misc

As this system govern loading as well as saving, maybe it could be called differently than Loader2. Like CodeLocator. Or VirtualImage :-)