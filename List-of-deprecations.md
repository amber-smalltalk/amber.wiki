# List of deprecated stuff

`[x]` is used to mark those that are already present in `deprecations-off` branch.

## Non-smalltalk deprecations

### loader callback: amber.GlobalFoo

[x] Use `amber.globals.GlobalFoo`.

### loader callback: amber.defaultAmdNamespace = "foo"; amber.initialize(); [x]

[x] Use `amber.initialize({"transport.defaultAmdNamespace": "foo"});`.

### loader callback: amber.smalltalk / amber.vm [x]

[x] Use `amber.core`.

### core api: .method({..., category: "foo", ...})

[x] Use `.method({..., protocol: "foo", ...})`.

### core api: .selector(...)

[x] Use `.st2js(...)`.

### core api: .convertSelector(...)

[x] Use `.js2st(...)`.

### core export: .vm

[x] Use `.api`.

### inlinejs: smalltalk / globals / _st

[x] Use `$vm` / `$globals` / `$recv`.

### amd: modules "amber_vm/foo"

[x] Use "amber/boot" and use `boot.exportedFoo`.
_Note: removed only from amber core. Needs to be removed from amberc code._

### amd: mapping "namespace/_source" to point to .st storage

Just do not map it and `.st` is stored to same location as `.js`.
_This will likely not be removed in 0.14._

### html: script src="amber_path/support/require.min.js"

[x] Include requirejs as project dependency via bower / npm / ... .

## Smalltalk deprecations

### annoucementSubscription block

[x] Use `announcementSubscription valuable`.

### annoucementSubscription block: foo

[x] Use `announcementSubscription valuable: foo`.

### aCollection contains: [ :each | ... ]

[x] Use `aCollection anySatisfy: [ :each | ... ]`.

### aString asSelector

[x] Use `aString asJavaScriptMethodName`

### aString asJavascriptSelector

[x] Use `aString asJavaScriptPropertyName`

### Smalltalk at: / at:ifAbsent: / at:put:

[x] Use `Smalltalk globals at:` etc.

### Smalltalk current

[x] Use `Smalltalk`.

### Smalltalk vm

[x] Use `Smalltalk core`.

### Smalltalk createPackage: 'Foo' properties: bar

[x] Use `Smalltalk createPackage: 'Foo'`. No way to set properties.

### SmalltalkImage current

Use `Smalltalk`.
_This will likely not be removed in 0.14._

### aMethodContext temps

[x] Use `aMethodContext locals`.

### self try: [ code ] catch: [ handler ]

[x] Use `[code] tryCatch: [ handler ]`.

----
This list is work in progress. Add a deprecation which is still missing in it.
