# Install Me:
We'll introduce you to 3 ways of downloading The Spartanizer plugin.
## First things first:
This is the easiest and most recommended way to download the plugin.
- Installation button (drag to your eclipse workspace)
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2617709" class="drag" title="Drag to your running Eclipse workspace to install Spartan Refactoring"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install Spartan Refactoring" /></a>
- Just Drag&Drop to your eclipse IDE and follow the instructions that will pop
- For more info, see the plugin's [page](https://www.google.co.il/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwj7p7iPwL7PAhUrI8AKHW87AVsQFggaMAA&url=https%3A%2F%2Fmarketplace.eclipse.org%2Fcontent%2Fspartan-refactoring-0&usg=AFQjCNFaOBCLW8-CKYYnfLFCjakdWM1qjA&sig2=Z1zbbkq96-iECkhmMf5Qcw&bvm=bv.134495766,d.ZGg) on eclipse marketplace[This plugin's](https://www.google.co.il/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwj7p7iPwL7PAhUrI8AKHW87AVsQFggaMAA&url=https%3A%2F%2Fmarketplace.eclipse.org%2Fcontent%2Fspartan-refactoring-0&usg=AFQjCNFaOBCLW8-CKYYnfLFCjakdWM1qjA&sig2=Z1zbbkq96-iECkhmMf5Qcw&bvm=bv.134495766,d.ZGg)
Just Drag&Drop to your eclipse IDE and follow the instructions that will pop
## Installing from a jar file
1. Download the jar file from the latest [Release].
2. Close Eclipse.
3. Put the jar file in eclipse/dropin folder.
4. Start Eclipse. 

## Compiling from source
#### Using Git in command line and Gradle
By assuming that the current directory is at relative path "?", Clone the repository by:

```
git clone https://github.com/SpartanRefactoring/Spartanizer.git
```
#### Using Git in command line and Gradle
After cloning the repository, you have to build the gradle project:
1. You may be required to download the updated version of the Eclipse gradle plugin:
Help -> Install new software -> add -> Name=Gradle, Location=http://download.eclipse.org/buildship/updates/e46/releases/2.x 
then:
Help -> Installation details -> left click "Buildship: eclipse plugins for Gradle" -> Update

2. In Eclipse, go to “File->Import->Existing Gradle Project” and choose the `Main` directory
(not the parent directory“spartan-refactoring”).

3. Let Eclipse download and import all the required dependencies (including Eclipse Tycho). This may
take a few minutes if done for the first time (Maven caches packages in the `~/.m2/repository`).
Restart Eclipse if necessary.


Now, in order to run the plugin:

1. Open Eclipse and go to "*Install New Software...*". From the list of install
   sites, pick *The Eclipse Project Updates* and make sure you've installed all
   the items from the categories **Eclipse Platform**, **Eclipse Platform SDK**
   and **Eclipse Plugin Development Tools**. Failure to install one of these
   will result in import errors.

2. In the package explorer, go to `SpartanizerPlugin`->`plugin`->`Launch-Configurations`, right click `Eclipse Application.launch` and choose `Run As`->`Eclipse Application`.

3. Go to *File -> Export...*. Under the *Plug-in Development category*, choose
   the *Deployable plug-ins and fragments*, and continue until the plug-in has
   been built successfully.

## Building the project:
### Getting started:
1. First of all, it is recommended (but not required) that you have the standard working environment for this project:
 
*  [Ubuntu Linux](https://www.ubuntu.com/download/desktop)
* [ Eclipse Neon](https://www.eclipse.org/downloads/eclipse-packages/) or higher
* Java 8 Programming
* Formatting conventions
* Spartan programming
* Fixed cleanup routine
* Highest level of warning settting
* Git command line

2. You will have to clone the github repo:
```
git clone https://github.com/SpartanRefactoring/Spartanizer.git
```
3. In Eclipse, go to “File->Import->Existing Maven Project” and choose the **`SpartanRefactoring`** directory
(not the parent directory“spartan-refactoring”! Ensure that specifies `il.org.spartan.refactoring`” in the
installation window, without `.parent`).
4. In Eclipse, go to “Help->Install new software” and install everything in the categories:
 *  “Eclipse Platform”, 
 * “Eclipse Platform SDK”, 
 * “Eclipse Plugin Development Tools”. 
Wait until everything has been installed and restart the IDE.
**This step is important in order for the project to be built without errors!**
That's it! you can run the project unit tests, or run as a plugin, both described below and both will also build the project automatically.
### Running the plugin:
1. right click on the project folder
2. click on “Run as -> Eclipse application”
3. enjoy
### Running the unit tests:
1. right click on the project folder
2. click on “Run as ->Junit Test”
3. enjoy

Good Luck 😄 
 