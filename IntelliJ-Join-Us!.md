## Last Joiner Policy
As you can understand most of us do not join/leave the project on a daily basis. This means that this page is doomed to be obsolete. It is always the responsibility of a new joiner to follow the instructions in this page, and if they fail, fix them.

In fact, if you used the page, you should almost always update it.

# Joining 
To join the project, you should first of all clone the project:

```sh
git clone https://github.com/SpartanRefactoring/Main.git
```

Now you should follow the steps described below.

## Downloads

- Download IntellliJ community edition 2017.1

- Download and install the latest JDK (1.8.X) fit for your system from here:
http://www.oracle.com/technetwork/java/javase/downloads/index.html

## Importing The Project and Preparing Your Environment

- After cloning the project, launch intellij and open the project by clicking _**import project**_ and choosing the  project folder.

- Choose **_Import project from external model_** and mark **_Gradle_**:

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839782/7af21f22-1d69-11e7-9c67-efe8f8420121.png)

- In the next window make sure to mark **_Use gradle wrapper task configuration_**:

  ![image](https://user-images.githubusercontent.com/22842727/27765039-b502b478-5eb0-11e7-88e7-c3b17d7246fc.png)

- Go on and press finish (no need to change other settings).

  **Now Gradle will start importing jars needed for the project, it might take a while so don't be alarmed if it's not ready right away.**

- if the next window appears, just press OK:

  ![image](https://user-images.githubusercontent.com/22842727/27765184-eb6a3a74-5eb3-11e7-8227-3340d7fba873.png)

- Go to **_file-> project structure_**, and under Project SDK hit **_new->intellij platform plugin SDK_**:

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

  ![image](https://user-images.githubusercontent.com/22842727/27765330-151bd438-5eb7-11e7-9f5c-017774e028b7.png)

- Select the folder where you cloned the intelliJ community source code, and in the next window choose all the files:
 
 ![image](https://cloud.githubusercontent.com/assets/22842727/24839459/4b59b7d0-1d63-11e7-9084-b821a4082f2e.png)

- Hit apply and OK.

- Again, in the project structure window, choose modules, for all the modules under `il.org.spartan.intellij-spartanizer` do the next steps: choose the module, go to the dependencies tab, and make sure the default module sdk is the one we have just created:

  ![image](https://user-images.githubusercontent.com/22842727/27765435-59319476-5eb9-11e7-97b9-bbc898450d53.png)

All done! You should be able to run the project! When running an intellij plugin project, the result is the spawning of another intellij, containing the plugin!

## Compiling and Running

- In the view menu press _**View | Tool Windows | Gradle**_ : 

  ![image](https://cloud.githubusercontent.com/assets/22842727/24839801/eab08af6-1d69-11e7-937a-8535ad464bf4.png)

- Now you will see the Gradle projects menu, to compile the plugin find _**il.org.spartan.intellij-spartanizer | Tasks | intellij | buildPlugin**_ and double click it:

![image](https://user-images.githubusercontent.com/22842727/27765456-d7e5a1d6-5eb9-11e7-8246-5f876bdd36c4.png)

- When the compilation process is finished double click _**il.org.spartan.intellij-spartanizer | Tasks | intellij | runIde**_ to run the plugin:

![image](https://user-images.githubusercontent.com/22842727/27765462-06e9217e-5eba-11e7-923d-6df356600d71.png)

A new instance of intellij will be launched, and this instance will be running the plugin!
You will be getting tips while writing your code in this window.
