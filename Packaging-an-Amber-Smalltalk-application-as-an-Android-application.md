# Introduction

This page describes how to create an Android application from an Amber smalltalk application by using the standard Android SDK, without any additional libraries.

Currently these are a set of hints designed for an experienced Android developer, rather than a step-by-step recipe. Sorry!

# How to do it

Create an application with only one Activity that contains only one fullscreen widget, the WebView.

Copy the smalltalk code to the application:
* I put js directory into assets dir of the application.
* I also put examples/myproject

On index.html of myproject, I set deploy:true to load only minimum Amber code.

On onCreate methods, I access the webview, enable javascript and load my example:

```java
WebView webview = (WebView) findViewById(R.id.webview);
webview.getSettings().setJavaScriptEnabled(true);
webview.loadUrl("file:///android_asset/examples/myproject/index.html");
```

Put these lines in my project's AndroidManifest.xml:

```xml
    <uses-sdk android:minSdkVersion="8" />
    <uses-permission android:name="android.permission.INTERNET"></uses-permission>
```

I don't know if it is correct or nescessary to do this. Perhaps the minSdkVersion could be less than 8 and INTERNET is not really accessed, just local file.

# Potential Problems

## Multiple versions of WebView

Every version of Android comes with a different HTML5 engine. For example, newer versions of Android come with the V8 JIT engine, so they run JavaScript much faster than older versions of Android. Be sure to test your application (using the Android Emulator) on every version of Android you plan on supporting.

(Originally adapted from a news post: [https://groups.google.com/d/msg/amber-lang/sfexxES_ZGM/n3h1taN6B7wJ])