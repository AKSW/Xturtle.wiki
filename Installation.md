At the moment, we don't provide an update site. You'll need an eclipse with installed Xtext framework (2.3.1 or later). The editor plugins are available in the [download branch](https://github.com/AKSW/Xturtle/tree/releases) until this github feature will disappear. Afterwards, I will probably make them available on my homepage.

Putting the extracted jars into eclipse's dropins folder should do the trick.

For those not having an eclipse, the easiest option is to use the latest [itemis distro](http://xtext.itemis.com/xtext/language=en/36553/downloads) where Xtext is already installed.

If you have an eclipse installation, you can use the composite [Xtext update site](http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/) for installing the necessary Xtext components.

You'll know that the editor is working, if you open a .ttl file and you are asked if you want to add the Xtext-Nature to the project. Further, on invoking code completion (ctrl-space) in the first line, something should happen...