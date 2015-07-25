# 0.17 deprecations (scheduled)

List of deprecations that are pending to remove in 0.17 version follows.
To see list of deprecations removed in 0.14, scroll down to "0.14 deprecations".

Deprecation that are already removed are checked.

_Note: This list is work in progress. Add a deprecation which is still missing in it._


## Non-smalltalk deprecations

### amber-dev/lib/Test.st

- [ ] Use amber-dev/lib/NodeTestRunner.st/.js instead

### cli amberc -m / -M / Program (generating node executable)

- [x] Use `r.js` / `r.js.cmd` or `requirejs` grunt task (you can start with
existing one for the test runner in `amber init`-generated project).

### amberc grunt task main_class / main_file / output_name (generating node executable)

- [x] Use `r.js` / `r.js.cmd` or `requirejs` grunt task (you can start with
existing one for the test runner in `amber init`-generated project).

## Smalltalk deprecations

### PlatformInterface ajax: opt, anInterfacingObject ajax: opt

- [ ] Include `Wrappers-JQuery` package from `amber-contrib-jquery` bower package and use `JQuery current ajax: opt`, or use any other AJAX library / HTTP client library of your own choice. You may also change your code to use `XMLHttpInterface` API and get an instance of one with `Platform newXhr`.

### BrowserInterface class

- [x] Use `Terminal` or `Platform`. This class was never meant to use directly.

### PlatformInterface alert: anObject

- [ ] Use `Terminal alert: anObject`

### PlatformInterface confirm: anObject

- [ ] Use `Terminal confirm: anObject`

### PlatformInterface prompt: anObject

- [ ] Use `Terminal prompt: anObject`

### PlatformInterface prompt: anObject default: anotherObject

- [ ] Use `Terminal prompt: anObject default: anotherObject`

### PlatformInterface globals

- [ ] Use `Platform globals`

### PlatformInterface existsGlobal: aString

- [ ] Use `Smalltalk existsJsGlobal: aString`


# 0.14 deprecations (nearly all removed)

## Non-smalltalk deprecations

### loader callback: amber.GlobalFoo

- [x] Use `amber.globals.GlobalFoo`.

### loader callback: amber.defaultAmdNamespace = "foo"; amber.initialize();

- [x] Use `amber.initialize({"transport.defaultAmdNamespace": "foo"});`.

### loader callback: amber.smalltalk / amber.vm

- [x] Use `amber.core`.

### core api: .method({..., category: "foo", ...})

- [x] Use `.method({..., protocol: "foo", ...})`.

### core api: .selector(...)

- [x] Use `.st2js(...)`.

### core api: .convertSelector(...)

- [x] Use `.js2st(...)`.

### core export: .vm

- [x] Use `.api`.

### inlinejs: smalltalk / globals / _st

- [x] Use `$core` / `$globals` / `$recv`.

### amd: modules "amber_vm/foo"

- [x] Use "amber/boot" and use `boot.exportedFoo`.

### amd: mapping "namespace/_source" to point to .st storage

- [ ] Just do not map it and `.st` is stored to same location as `.js`.
_Retained, not recommended._

### html: script src="amber_path/support/require.min.js"

- [x] Include requirejs as project dependency via bower / npm / ... .

## Smalltalk deprecations

### annoucementSubscription block

- [x] Use `announcementSubscription valuable`.

### annoucementSubscription block: foo

- [x] Use `announcementSubscription valuable: foo`.

### aCollection contains: [ :each | ... ]

- [x] Use `aCollection anySatisfy: [ :each | ... ]`.

### aString asSelector

- [x] Use `aString asJavaScriptMethodName`

### aString asJavascriptSelector

- [x] Use `aString asJavaScriptPropertyName`

### Smalltalk at: / at:ifAbsent: / at:put:

- [x] Use `Smalltalk globals at:` etc.

### Smalltalk current

- [x] Use `Smalltalk`.

### Smalltalk vm

- [x] Use `Smalltalk core`.

### Smalltalk createPackage: 'Foo' properties: bar

- [x] Use `Smalltalk createPackage: 'Foo'`. No way to set properties.

### SmalltalkImage current

- [ ] Use `Smalltalk`.
_Retained to comply with use of `current` as singleton instantiator elsewhere._

### aMethodContext temps

- [x] Use `aMethodContext locals`.

### self try: [ code ] catch: [ handler ]

- [x] Use `[code] tryCatch: [ handler ]`.

