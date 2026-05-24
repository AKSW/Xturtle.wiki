After a lengthy quiet period, some work has been done on Xturtle.
The plugin verion 2.X should be compatible with recent Eclipse versions.
Support for parts of the new syntax has been implemented.
[Oomph](https://wiki.eclipse.org/Eclipse_Oomph_Installer) setups for developing and using Xturtle have been created.
For Development use Eclipse IDE for Java and DSL Developers 2022-06 and the [development setup file](https://raw.githubusercontent.com/AKSW/Xturtle/master/xturtleDev.setup).
The setup file does not include the Xtext dependencies, anymore.
The project's web page contents have been moved to the Git repository.

## Contents
* [Introduction](wiki/Project-Brainstorming)
* [Installation](wiki/Installation)
* [Editor Features](wiki/Editor-Features) and some hints for [usage](wiki/Usage)
* [technical Basics (language/linking)](wiki/Language-and-linking-basics) explaining some restrictions wrt linking.

## Known Limitations
* All vocabulary must exist in ttl format and be linked [locally](wiki/Project-Brainstorming#scope). See [Usage](Usage#cross-project-linking) for an explanation how to do the linking.
* SPARQL prefix and base syntax is and will not be supported.
* Incorrect escape sequences and IRI syntax errors ([currently addressed issue](https://github.com/AKSW/Xturtle/issues/67)) are not properly detected.
* Not the entire character range is supported in all cases. In most cases, you should not notice that.
* Content assist problem for local names containing full stop ([simple workaround exists](https://github.com/AKSW/Xturtle/issues/68))

Try out the snapshot version by installing Xturtle from the snapshot update site

```
http://xturtle.nittka.de/snapshot/site.xml
```

We have tried to minimize the syntactic limitations. If you have examples that you think should be supported as well, please file an issue or send an email to alex(at)nittka.de.