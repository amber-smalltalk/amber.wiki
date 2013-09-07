To load Amber, you should add these `<script>` tags into your page (placement to `head` or at the end of `body` at your own discretion):

```
    <!-- 1 -->
    <script src="path_to_amber/support/requirejs/require.min.js"></script>
    <!-- 2 -->
    <script src="path_to_amber/support/amber.js"></script>
    <!-- 3 -->
    <script>
        require.config({paths:{
            <!-- 4 -->
            'biz_corp_clientlib': 'path_to_corp_clientlib/js',
            'gh_author_foolib': 'path_to_foolib/js',
            'biz_corp_app': 'code/js',
            <!-- 5 -->
            'biz_corp_app/_source': 'code/st'
        }});
        require([
            <!-- 6 -->
            "amber/devel",
            <!-- 7 -->
            "gh_author_foolib/FooLib-Backend",
            "gh_author_foolib/FooLib-Frontend",
            "biz_corp_clientlib/CorpClient-Bar",
            "biz_corp_clientlib/CorpClient-Baz",
            "biz_corp_app/CorpApp-Model",
            "biz_corp_app/CorpApp-Client"
        ], function (smalltalk) {
            <!-- 8 -->
            smalltalk.defaultAMDNamespace = 'biz_corp_app';
            <!-- 9 -->
            smalltalk.initialize();

            <!-- 10 -->
            smalltalk.Browser._open();
            smalltalk.AppLogic._start();
        });
    </script>
```

Notes:

1. _Loading AMD loader_
  * `path_to_amber` can be anything - relative path, absolute path or full URL.
  * You need not to load `require.js` AMD loader from amber, you can load it from any other place you want.
  * Not tested, but amber should play just fine with any conforming AMD loader.
2. _Loading amber.js script that configures AMD loader_
  * `path_to_amber` can be anything - relative path, absolute path or full URL, it depends how you deploy / decide to load amber from.
  * `amber.js` is built so that it can appear after `require.js` but also before it - it the former case it properly configures `require.js`, it the latter case it prepares the configuration into `require` global, using the feature of `require.js` that uses contents of `require` global, if it exists, as the configuration upon loading itself.
3. _Hand-written script that actually loads Amber including your packages_
  * it is only required that things described later happen, in that order, sometimes after (1) and (2), but you can structure them as you wish; using `<script>` tag with presented structure is just a convention.
