# Installing Xturtle
## Requirements
XTurtle requires Eclipse with the Xtext plugin installed.

Option 1: For those not having a pre-installed eclipse, the easiest option is to use the latest [itemis distro](http://xtext.itemis.com/xtext/language=en/36553/downloads) where Xtext is already installed. 

Option 2: If you are already using Eclipse, you are required to install Xtext. The composite Xtext update site is:
```
http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/
```
For installing the necessary Xtext components. Minimal requirement are Xtext runtime and Xtext UI from Xtext 2.3.1. (A quick test indicates that the editor can be used under Eclipse Kepler with Xtext 2.4.2. as well. If you experience problems with certain features, please report a bug.)

## Eclipse plugins
Eclipse plugins can be installed via `Help->Install New Software` and then adding the update site of the plugin.

## Installation of XTurtle
Starting from an existing eclipse installation, you can install Xturtle by using the update site
```
http://xturtle.aksw.org/
```
During the installation, you have to trust a certificate named `cn=Sebastian Tramp` with the Thumbprint `D4 30 D2 EF 31 78 40 DF F8 DA 6A F7 F7 EC 89 BB CF 92 44 82`. This may change in the future.


You'll know that the editor is working, if you open a .ttl file and you are asked if you want to add the Xtext-Nature to the project. Further, on invoking code completion (ctrl-space) in the first line, something should happen...

## My first Xturtle project.
### Creating the project
In the file menu choose `New->Other->Xtext->Xturtle Project` and hit `Next`. Enter the project name `my.first.xturtle.project` and hit `Finish`. The project is created and an initial file is opened. Type the following text at the end of the file: `<> a o`
Now invoke code completion (ctrl-space). The only entry "owl" is already selected (it is proposed as there is a prefix directive for owl). Hit enter.
Invoke code completion again and note that no subject of the owl namespace is proposed.
### Importing default vocabulary into the workspace
In the Xturtle repository we provide some commonly used vocabulary.

1. Download [develop.zip](https://github.com/AKSW/Xturtle/archive/develop.zip) and save it somewhere on your disk.
2. In the file menu choose `Import->General->Existing Projects into Workspace` and hit `Next`. Choose `Select archive file`, browse to the file's location, select and open it. In the Import dialog, you now see all available projects. Deselect all the ones starting with "de.itemis" and hit `Finish`.
3. Your workspace should now contain the vocabulary projects.

### Making the vocabluary available
Open the context menu of `example.ttl` (either in the editor or in the package explorer) and choose `Validate`. This is necessary as importing new projects does not cause revalidation of a file.
There should be a quickfix marker for the first line of the file (light bulb with blue i left of `@prefix`). Click on that. A single quick fix `add project reference to xturtle.core` should appear. Select it and hit enter.

If you now continue typing the last line `<> a owl:Ont` and invoke code completion, the list should not be empty anymore.