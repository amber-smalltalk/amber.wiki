# List of deprecated stuff

## Non-smalltalk deprecations

### loader callback: amber.GlobalFoo

Use `amber.globals.GlobalFoo`.

### loader callback: amber.defaultAmdNamespace = "foo"; amber.initialize();

Use `amber.initialize({"transport.defaultAmdNamespace": "foo"});`.

### loader callback: amber.smalltalk / amber.vm

Use `amber.core`.

### core api: .method({..., category: "foo", ...})

Use `.method({..., protocol: "foo", ...})`.

### core api: .selector(...)

Use `.st2js(...)`.

### core api: .convertSelector(...)

Use `.js2st(...)`.

### core export: .vm

Use `.api`.

### inlinejs: smalltalk / globals / _st

Use `$vm` / `$globals` / `$recv`.

### amd: modules "amber_vm/foo"

Use "amber/boot" and use `boot.exportedFoo`.

### amd: mapping "namespace/_source" to point to .st storage

Just do not map it and `.st` is stored to same location as `.js`.
_This will likely not be removed in 0.14._

### html: script src="amber_path/support/require.min.js"

Include requirejs as project dependency via bower / npm / ... .

## Smalltalk deprecations

### annoucementSubscription block

Use `announcementSubscription valuable`.

### annoucementSubscription block: foo

Use `announcementSubscription valuable: foo`.

### aCollection contains: [ :each | ... ]

Use `aCollection anySatisfy: [ :each | ... ]`.

### aString asSelector

Use `aString asJavaScriptMethodName`

### aString asJavascriptSelector

Use `aString asJavaScriptPropertyName`

### Smalltalk at: / at:ifAbsent: / at:put:

Use `Smalltalk globals at:` etc.

### Smalltalk current

Use `Smalltalk`.

### Smalltalk vm

Use `Smalltalk core`.

### Smalltalk createPackage: 'Foo' properties: bar

Use `Smalltalk createPackage: 'Foo'`. No way to set properties.

### SmalltalkImage current

Use `Smalltalk`.

### aMethodContext temps

Use `aMethodContext locals`.

### self try: [ code ] catch: [ handler ]

Use `[code] tryCatch: [ handler ]`.

----
This list is work in progress. Add a deprecation which is still missing in it.
