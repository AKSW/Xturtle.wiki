After a lengthy quiet period, some work has been done on Xturtle.
Support for parts of the new syntax has been implemented. [Oomph](https://wiki.eclipse.org/Eclipse_Oomph_Installer) setups for developing and using Xturtle have been created. The project's web page contents will be moved to the Git repository and the release update site is currently not available - at the moment I would suggest trying out the snapshot version, anyway.

##Contents
* [Introduction](wiki/Project-Brainstorming)
* [Installation](wiki/Installation)
* [Editor Features](wiki/Editor-Features) and some hints for [usage](wiki/Usage)
* [technical Basics (language/linking)](wiki/Language-and-linking-basics) explaining some restrictions wrt linking.

##Known Limitations (of the snapshot version)
* SPARQL prefix and base syntax is and will not be supported.
* Incorrect escape sequences and IRI syntax errors are not properly detected.
* Not the entire character range is supported in all cases. In most cases, you should not notice that.
* Colons in local names are not supported, but I am experimenting with that language feature.

Try out the snapshot version by installing Xturtle from the snapshot update site

```
http://xturtle.nittka.de/snapshot/
```

We have tried to minimize the syntactic limitations. If you have examples that you think should be supported as well, please file an issue or send an email to alex(at)nittka.de.