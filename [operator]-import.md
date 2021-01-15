```lisp espresso
import "package"; # import the default module of a package.
import "package/"; # import the default module of a package.
import "package/module"; # import a particular module in a package.

import "$package"; # import a native npm module .
import "$package/"; # import a native npm module.
import "$package/module"; # import a particular sub-module in a native npm module .

import "/module"; # import a local module from current package root. Therefore, it's forbidden to import a module on an absolute path.
 import "./module"; # import a local module from the same directory of the calling module.
import "../module"; # import a local module from the parent directory of the calling module.

```