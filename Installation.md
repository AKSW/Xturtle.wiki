# Installing Xturtle
Starting from an existing eclipse installation, you can install Xturtle by using the update site
```
http://xturtle.aksw.org/
```
During the installation, you have to trust a certificate named `cn=Sebastian Tramp` with the Thumbprint `D4 30 D2 EF 31 78 40 DF F8 DA 6A F7 F7 EC 89 BB CF 92 44 82`. This may change in the future.

Since Xtext is a dependency of the Xturtle editor, you need to install it as well. For those not having an eclipse, the easiest option is to use the latest [itemis distro](http://xtext.itemis.com/xtext/language=en/36553/downloads) where Xtext is already installed. If you have an eclipse installation, you can use the composite Xtext update site
```
http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/
```
for installing the necessary Xtext components. Minimal requirement are Xtext runtime and Xtext UI from Xtext 2.3.1. (A quick test indicates that the editor can be used under eclipse Kepler with Xtext 2.4.2. as well. If you experience problems with certain features, please report a bug.)

You'll know that the editor is working, if you open a .ttl file and you are asked if you want to add the Xtext-Nature to the project. Further, on invoking code completion (ctrl-space) in the first line, something should happen...

## Additional requirements for installation
For XTurtle to recognize vocabularies, and errors, you need to download and install vocabularies such as OWL, FOAF, DC, please read the usage notes as well: https://github.com/AKSW/Xturtle/wiki/Usage