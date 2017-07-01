# Install Me:
Before installing, check whether you have an older version of the plugin installed on your Eclipse: go to the main menu and choose `Help`->`Installation Details`, search for the Spartan Refactoring plugin, if it appears there, uninstall it. Then restart Eclipse.

[comment]: <>(##Installing from the Eclipse MarketPlace)
[comment]: <>(This is the recommended way to install the plugin.)
[comment]: <>( - Installation button (drag to your eclipse workspace\) <a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2617709" class="drag" title="Drag to your running Eclipse workspace to install Spartan Refactoring"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install Spartan Refactoring" /></a>)
[comment]: <>(- Just Drag&Drop to your eclipse IDE and follow the instructions that will pop)
[comment]: <>(- For more info, see the plugin's [page](https://www.google.co.il/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwj7p7iPwL7PAhUrI8AKHW87AVsQFggaMAA&url=https%3A%2F%2Fmarketplace.eclipse.org%2Fcontent%2Fspartan-refactoring-0&usg=AFQjCNFaOBCLW8-CKYYnfLFCjakdWM1qjA&sig2=Z1zbbkq96-iECkhmMf5Qcw&bvm=bv.134495766,d.ZGg\) on eclipse marketplace\))
## Installing from a jar:
This is the recomended way to download the plugin.
1. Download the jar file from the latest [Release](https://github.com/SpartanRefactoring/Main/releases). Make sure not to download a release of the SpartanizeJ.
2. If your Eclipse is open, close it.
3. Put the jar file in eclipse/dropins folder.
4. Start Eclipse.
* In order to find the dropins folder in macOS- right click on Eclipse logo (in Finder, Applications folder) and choose `show package contents`. Then go to `Contents`->`Eclipse`->`dropins`
* Note that installing the plugin might slow down your IDE
## Compiling from source
#### Using Git and Gradle
Before we clone and import the project, we'd like to set the environment for plugin development:
* It is assumed you have git installed on your machine
* In Eclipse, go to `Help`->`Install new software` and under `Work with:` choose `The Eclipse Project Updates`

  Then install everything in the categories:
  - Eclipse Platform
  - Eclipse Platform SDK
  - Eclipse Java Development Tools
  - Eclipse Plugin Development Tools
  This part might take a few minutes

* You are required to have the updated version of the Eclipse gradle plugin. To download go to: `Help` -> `Install new software` -> `add` -> Name=Gradle, Location=http://download.eclipse.org/buildship/updates/e46/releases/2.x then choose "Buildship: eclipse plugins for Gradle" and Finish.

Under `Help`->`Installation Details` make sure you have:
* Eclipse Platform SDK and Eclipse SDK- version 4.6.2 or higher
* Buildship: Eclipse Plug-ins for Gradle- version 2.0.2 or higher

If not, choose `Update...`


Now we can finally import the project to Eclipse!

Go to `File`->`Import...` and choose `Git`->`Projects from Git` then choose `clone URI`.

As the URI insert: https://github.com/SpartanRefactoring/Main.git

In the Branch Selection window choose the HEAD (currently the HEAD is mazter)

When selecting a wizard choose: Import existing Eclipse projects

In Import Projects window: uncheck the fluent.ly project (the first one), and remain the rest of the projects checked- you should have 9 checked projects. Then press Finish and the Gradle build will start- this stage might take around 20-30 minutes.

When the Gradle build is done, you'll see some errors. In order for them to disappear close the il.org.spartan.intellij-spartanizer and il.org.spartan.intellij-spartanizer.test projects.









By assuming that the current directory is at relative path "?", Clone the repository by:

```
git clone https://github.com/SpartanRefactoring/Spartanizer.git
```
After cloning the repository, you have to build the gradle project:
1. You may be required to download the updated version of the Eclipse gradle plugin:
Help -> Install new software -> add -> Name=Gradle, Location=http://download.eclipse.org/buildship/updates/e46/releases/2.x 
then you can check under Help -> Installation details that you
Help -> Installation details -> left click "Buildship: eclipse plugins for Gradle" -> Update

2. In Eclipse, go to “File->Import->Existing Gradle Project” and choose the project's directory.

3. Let Eclipse download and import all the required dependencies (including Eclipse Tycho). This may
take a few minutes if done for the first time.
Restart Eclipse if necessary.

4. If some changes were made to files as a result of the gradle build, replace them with the HEAD version.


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

If the run have failed, you may try to right click in the project in the Project Explorer and choose `Gradle`->`Refresh Gradle Project` and also in the main menu `Project`->`Clean...` and choose to clean all projects.


# In Order to Use the Joystick
### For mac

1. Download Enjoyable from [here](https://yukkurigames.com/enjoyable/)

2. Create a text file on your computer containing [this](https://raw.githubusercontent.com/SpartanRefactoring/Main/mazter/plugin.enjoyable), name it plugin.enjoyable

3. Open Enjoyable while the Joystick is plugged in and choose from the menu : Mappings -> Import

4. Import the plugin.enjoyable

5. Press the right arrow on the main screen

### For Linux

1. Download and follow the instructions [here](http://qjoypad.sourceforge.net/#screenshots)

2. Configure Qjoypad to support the following shortcuts:
* `ctrl` - Back Button 
* Scroll Up\Down - Joystick Back\Forward
* keys 8 \ 9 - Joystick Right\Left


Good Luck 😄 
 