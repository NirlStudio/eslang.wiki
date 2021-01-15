```python espresso
(@ # all fields are optional.
  name: "a preferred short name of this package",
  version: "decade.year.build", # espresso versioning.
  description: "a free form description of this package.",
  author: "free form copy right owner information.",
  license: "a common license type name or all rights reserved by default.",
  dependencies: (@
    ref-name: (@ # ref-name is the name this dependency is referenced in this package.
      uri: "a comma separated git repo url or file system path(s). The first one
            is taken as the package's identifier, but the last one will be tried
            firstly in installation, so a local repo can override a remote one
            which still acts as the package id.
            uri shortcuts will be intercepted as their full urls in installation.
            if a package.json exists, all $github, yarn/npm packages will be ignored.",
      tag: "the optional tag. otherwise the latest main/master branch will be used."
    ).
    "$npm-pkg": "version", # both name & version will be literally passed to npm command.
    ...
  ).
  development: (@
    team: (@
      "contributor name/contact": "freeform introduction",
      ...
    ),
    dependencies: (@ # development only dependencies.
      ref-name: (@ # the same with top-level structure.
        uri: "",
        tag: ""
      ).
      "$npm-pkg": (@ # the same with top-level structure.
        uri: "",
        tag: ""
      ).
      ...
    ).
  ).
).
```