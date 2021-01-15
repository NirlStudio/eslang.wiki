# Concepts
## Module
Any ES file is a module. 

_note: A JS file will server as a native module._

### Data module
A data module does not explicitly export any entities. Generally, it can be loaded by [[operator]**load**](). It can also be manually read and evaluated by application code.

_note: The evaluation result of a data module can still be program entities since program entities are also data._

### Program Module
A program module is an ES file which explicitly export entity(ies). Generally, it should be loaded by [[operator]**import**]().
But a special use case is that it can also be loaded by [[operator]**load**]() to create an [[TODO]**alternative instance**]() of a module. 

### Loader module
This is a special module to serve remote execution, a web app or running an app deployed on a web site. For now, it only consists of [operator]**fetch** and a list of modules.

## Package
A package is a directory in the file system. It may contain **zero** or module(s) and other optional information.

_note: Based on the design principle of [**No Error, Only Warning**](), an empty folder is a lawful es package which will trigger a._

### @package.es
A module contains the optional meta information of a package. It may contain:
* package name, license, copyright, description, etc.
* dependent ES packages and native npm modules.
This meta module should be checked in with other package content.

### @installation.es
This module stores the mapping of all installed ES package(s) from their URI/id to the directory. It will be created and maintained by [tool]**esp**.
Generally, This meta module should not be checked into code repository.

### @dependency.es
It stores the mapping of installed packages and how they are going to be referenced. 
Based on the decentralised design of Espresso Script, a module can be reference by an arbitrary name which is decided by the dependant package. Runtime modules can only be referenced as their generic names. More system modules may be introduced with the development of ES runtime.
Generally, This meta module should not be checked into code repository.

### packages/
This is a directory under a package. It will be created and maintained by [tool]**esp**.
Generally, This directory should not be checked into code repository.

### build/
This is a reserved name to be used by [tool]**esp** in building, packaging & publishing.
Generally, This directory should not be checked into code repository.

### index.es
This is the default module of this package. A ES package can be referenced like a npm module. [TBD]But it's recommended that a module only exports its public entities through its default module.

### package.json
This file will be fully managed by the native package manager(s), e.g: npm or yarn.

### node_modules
This directory will be fully managed by the native package manager(s), e.g: npm or yarn.
