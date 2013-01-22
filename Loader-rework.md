*An example scenario:* When writing library for Amber, I'd like to have Amber itself, the library and also test/example/demo code available.

*A more complicated scenario:* There is an ecosystem built around Amber and there are third party libraries available. I then want to have core Amber, some third party libraries (both former and latter maybe in some CDNs), then my local libraries/modules, the code I am working on, its tests and its demos/examples available for loading; having every piece in different places, possibly.

For now, I could have two things pretty easily (library plus Amber itself), but it is hard to have more.

So I think the loader should be updated, to somehow allow loading packages from more locations, Maybe also allow storing them as well to different locations from IDE could be supported as well, but it is another, though related, topic; generally it would be sufficient if only one of the tiers would be writable. But we need the ability to have more of them for reading.

I personally think the loader should allow to put Amber libraries into npm (thus, dependencies solved on server / deploy side), and have the possibility to load them from the npm structure.

A fairly easy, general solution could be instead:

    loadAmber({
      packages: ['Foo', 'Bar'],
      packageHome: '../lib'
    });

to be able to use:

    loadAmber({
      packages: {
        '../lib': ['Foo', 'Bar', { './relative': 'Baz' }],
        'system/path': [ 'Quux' ],
        'https://cdn.amber-lang.net': [ 'FancyPants' ]
      }
    });

IOW, to allow to put *PackageTree* structure into `packages` field, which is defined as:

  - If *PackageTree* is a string, it is the name of the package to load, from "actual" path;
  - if *PackageTree* is an array, it is list of sub-*PackageTree*s
  - if *PackageTree* is an object (aka hash), its keys are paths and values are sub-*PackageTree*s. For each key-value pair, a path is modified according to the key (append to actual path if relative, set if absolute) and value is loaded with thus modified path.

This is of course only one of the possibility, slightly inspired by the way relative as well as system-resolved paths exist in node's `require` (plus `https://...` added for the CDN case).

I see weaknesses in this naive solution that it has little means to show the dependencies (read: order og loading). But maybe it is good enough - array gives opportunity to give some order; and if order should be important for keys as well, it could be introduced, for example like this:

    loadAmber({
      packages: {
        '1 ../lib': ['Foo', 'Bar', { './relative': 'Baz' }],
        '100 system/path': [ 'Quux' ],
        '-20 https://cdn.amber-lang.net': [ 'FancyPants' ]
      }
    });

That is, inside one hash, one form key as 'path' or 'priority path' (the former has 0).

The nice properties of this solutions are:
  - it is backward compatible (you can treat `packageHome` as a way to tell where "system-resolved" paths start), and
  - it allows you to put your module in any folder structure if it internally only uses relative loading; you can then take the *PackageTree* you used in your project and reuse it to load from your structure.

To illustrate the latter, suppose you develop something which you load by:

    loadAmber({
      packages: {
        'lib': [ { './helpers': 'Quux' }, 'Foo', { './bar': [ 'Bar', 'Baz' ] } ],
        'tests': 'Tests'
      }
    });

You have your library/module code loaded from `lib/helpers/Quux`, `lib/Foo`, `lib/bar/Bar` and `lib/bar/Baz`. When used inside the bigger project, you can do, for example:

    loadAmber({
      packages: {
        'app': 'App',
        'http://my-module.mycdn.com/lib': [ { './helpers': 'Quux' }, 'Foo', { './bar': [ 'Bar', 'Baz' ] } ],
        // and others
      }
    });
