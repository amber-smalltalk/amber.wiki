`0.14.13` release extracted a few things.

To update cli, do

```
npm install -g amber-cli
```

This should reinstall `amber-cli` with the newest project template.

To update your projects, do
```
bower install "amber#^0.14.14" --save
bower install "helios#>=0.5.0" --save-dev
bower install "amber-contrib-legacy#>=0.2.1" --save-dev
npm install "amber-dev@^0.5.0" --save-dev
# If you used Web package
bower install amber-contrib-web --save
# If you used 'JQuery current' or 'asJQuery' message
bower install amber-contrib-jquery --save
grunt devel
```

You don't need to install `amber-contrib-jquery` if you installed `amber-contrib-web`, as the former is the dependency of the latter.

Things that were extracted:

 - `Web` into its own repo
 - `Wrappers-JQuery` into its own repo
 - UI dialogs from `PlatformInterface` to `Terminal` class,
 - JS platform bridge from `PlatformInterface` to `Platform` class.

The whole `PlatformInterface` class is deprecated, look at [[List of deprecations]] or JS console with deprecation messages to learn what to use instead.
