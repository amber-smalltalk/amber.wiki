Between 0.14.0 and 0.14.1, the core was slimmed by extracting `Examples`, `Benchfib` and `IDE` packages into `amber-attic` repo.

So, if you want to have legacy IDE still loaded during developlment, do this:

```
bower install amber-attic --save-dev
```

and add a line

```
'amber-attic/IDE'
```

(possibly with comma) in your `devel.js`. Then just run `grunt devel` and things work again (newly-created project includes these changes already).

In case you don't want to have legacy IDE loaded at all, just leave things as they are (Legacy IDE button will fail).