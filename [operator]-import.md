This operator is designed to import the exposed entities of a module, an ES package or a native npm package. So it intercepts its argument as a **package identifier**.

```lisp espresso
let pkg (import "package"); # import the default module of a package.
let pkg (import "package/"); # import the default module of a package.
let pkg (import "package/module"); # import a particular module in a package.

let pkg (import "$package"); # import a npm module .
let pkg (import "$package/"); # import a npm module.
let pkg (import "$package/module"); # import a particular sub-module in a npm module .

let pkg (import "/module"); # import a local module from current package root.
let pkg (import "//module"); # import a local module from an absolute path.
let pkg ( import "./module"); # import a local module from the same directory of the calling module.
let pkg (import "../module"); # import a local module from the parent directory of the calling module.
```

When importing a name, e.g: (import "./abc") without a "/" suffix, the runtime will look for "./abc.es" first, and try "/abc/index.es" after the first step fails.