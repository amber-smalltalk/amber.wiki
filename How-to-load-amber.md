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