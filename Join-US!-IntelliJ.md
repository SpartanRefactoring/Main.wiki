## Last Joiner Policy
As you can understand most of us do not join/leave the project on a daily basis. This means that this page is doomed to be obsolete. It is always the responsibility of a new joiner to follow the instructions in this page, and if they fail, fix them.

In fact, if you used the page, you should almost always update it.

# Joining 
To join the project, you should first of all clone the project:

```sh
git clone https://github.com/TechnionYP5777/Leonidas-FTW.git
```

Now you should follow the steps described below.

## Importing
- After cloning the project, launch intellij and open the project by clicking _**import project**_ and choosing the  project folder.

- Choose **_Import project from external model_** and mark **_Gradle_**:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839782/7af21f22-1d69-11e7-9c67-efe8f8420121.png)

- Go on and press finish (no need to change other settings).

Now the Gradle will start importing jars needed for the project, it might take a while so don't be alarmed if it's not ready right away.

## Preparing Your Environment

- Download IntellliJ community edition 2017.1

- Download and install the latest JDK (1.8.X) fit for your system form here:
http://www.oracle.com/technetwork/java/javase/downloads/index.html

- open the project, wait for intellij to finish all background loading.

- Go to file-> project structure, and under Project SDK hit new->intellij platform plugin SDK:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839142/c1fd373c-1d5d-11e7-86b8-b046fe0997dc.png)

- In the opened window select the installation folder of your intelliJ, hit ok:

  ![image](https://cloud.githubusercontent.com/assets/16507852/20651388/4d95ba64-b4ed-11e6-817a-4b9db7c841d4.png)

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839159/1783efde-1d5e-11e7-8abf-1a25d10571c4.png)

- when prompted to choose a JDK, choose the one you have just installed :

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839169/3ea6fb56-1d5e-11e7-9fb7-641585182723.png)
 
- set your project’s SDK as the newly created sdk:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839179/64fb5b3a-1d5e-11e7-99a2-6fe321a1baac.png)

- also make sure your project language level is 8 (in the same window).

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839198/c27301c8-1d5e-11e7-95d4-acbd330ee65d.png)

- clone the source code of intelliJ community edition to your machine, using the following git command:
  ```sh
  git clone --depth 1 https://github.com/JetBrains/intellij-community.git
  ```
  **--depth 1 is super important! You don’t want to be spending two days cloning!**

  Cloning the source code is needed in order to use the IntelliJ libraries such as PSI.

- still under the project structure window, choose SDKs, select the newly created SDK, hit the sourcepath tab, and click the + to add sources to the project:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839449/019235be-1d63-11e7-9102-6084ab02defc.png)

- Select the folder where you cloned the intelliJ community source code, and choose all of the files:
 
 ![image](https://cloud.githubusercontent.com/assets/22842727/24839459/4b59b7d0-1d63-11e7-9084-b821a4082f2e.png)

- Hit ok and apply.

- Again, in the project structure window, choose modules, for all the modules that start with `Leonidas-FTW` do the next steps: choose the module, go to the dependencies tab, and make sure the default module sdk is the one we have created:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839701/2e4a0f3c-1d68-11e7-9b3c-a30da4f5118f.png)

All done! You should be able to run the project! When running an intellij plugin project, the result is the spawning of another intellij, containing the plugin!

## Compiling and Running

- In the view menu press _**View | Tool Windows | Gradle**_ : 

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839801/eab08af6-1d69-11e7-937a-8535ad464bf4.png)

- Now you will see the Gradle projects menu, to compile the plugin find _**Tasks | intellij | buildPlugin**_ and double click it:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839839/6e5b1948-1d6a-11e7-8247-68c40633ed81.png)

- When the compilation process is finished double click _**Tasks | intellij | runIdea**_ to run the plugin:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839847/930ef1a6-1d6a-11e7-89cd-053506688499.png)

A new instance of intellij will be launched, and this instance will be running the plugin!
You will be getting tips while writing your code in this window.
