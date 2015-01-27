#Amber 0.14.3 released!

Hi!

We are happy to announce the release of Amber 0.14.3.
The team has once again been busy improving Amber to make it rock more than ever!

With 27 commits done by 2 contributors since 0.14.2, this release brings several important improvements as well as the usual bug fixes (9 total).

Commits: https://github.com/amber-smalltalk/amber/compare/0.14.2...0.14.3
Issues: https://github.com/amber-smalltalk/amber/issues?q=milestone%3A0.14.3+is%3Aclosed

From the previous 0.13.1 release, this makes it 143 commits by 4 contributors. And even more issues closed.


## Highlights of 0.14.3 vs 0.14.2:

* Package can specify external dependencies and import them as package-global vars. This allows for less fuss with dependencies in deploy.js and devel.js

## API changes:

```
#heliosClass is now #classTag
+ Compiler >>
  + eval:forPackage:
+ Behavior >>
  + packageOfProtocol:
+ Exporter >>
  + exportPackageContextOf:on:
  + exportPackageImportsOf:on:
+ Package >>
  + basicImports
  + imports
  + imports:
  + importsDefinition
  + importsFromJson:
  + importsAsJson
  + sortedImportsAsArray
  + validateImports:
+ Package class >>
  + named:imports:transport:
+ Association >>
  + importsString
+ String >>
  + importsString

```

## Other highlights from 0.13.1 up to 0.14.2 are:

* Slimmed core - es5-shim and IE8 compatibilty tweaks in amber-compat-* repos.
* Slimmed core - legacy IDE, Examples and Benchfib in own repo.
* Smalltalk optOut: used instead allowJavaScriptCalls to make jQuery work.
* Removed deprecated stuff and backward compatibility support code.
* You can wrap any object using #asJQuery.
* CodeMirror upgrade for Amber and Helios.
* Cleaned of all (as far as findable) uses of deprecated code.
* Recompile using `grunt` in Windows now does not add cr characters.

## API Changes

```
0.14.1:

* NativeFunction class >> constructor:[value:...] deprecated

+ NativeFunction class >>
  + constructorNamed:
  + constructorNamed:value:
  + constructorNamed:value:value:
  + constructorNamed:value:value:value:
  + constructorOf:
  + constructorOf:value:
  + constructorOf:value:value:
  + constructorOf:value:value:value:
  + functionNamed:
  + functionNamed:value:
  + functionNamed:value:value:
  + functionNamed:value:value:value:
  + functionNamed:valueWithArgs:
  + functionOf:
  + functionOf:value:
  + functionOf:value:value:
  + functionOf:value:value:value:
  + functionOf:valueWithArgs:
  + methodOf:this:
  + methodOf:this:value:
  + methodOf:this:value:value:
  + methodOf:this:value:value:value:
  + methodOf:this:valueWithArgs:
+ SmalltalkImage >>
  + optOut:
  + cancelOptOut:


0.14.0:

+ Object >>
  + asJQuery
  + asJQueryInContext:
+ BlockClosure >>
  + asJQuery
  + asJQueryInContext:

- AnnouncementSubscription >>
  - block
  - block:
- Collection >>
  - contains:
- String >>
  - asSelector
  - asJavaScriptSelector
- SmalltalkImage >>
  - at:
  - at:ifAbsent:
  - at:put:
  - current
  - vm
  - createPackage:properties:
- MethodContext >>
  - temps
- Object >>
  - try:catch:


0.13.2:

+ SourceArea class >>
  + codeMirror

```

We would like to thank the contributors who made this release possible.

/The Amber crew.