## IntelliJ Compatibility Versions
   The plugin can be installed on any IntelliJ (Community & Ultimate Editions) version not early than **IntelliJ 2014.1**
## Install Me
The plugin can be installed in one of two options:
### Option 1 - Download and Install from JetBrains Plugins Repository

- Open Intellij IDEA Community Edition
- Go to On File -> Settings -> Plugins -> Browse repositories

  ![image](https://cloud.githubusercontent.com/assets/15859817/21104064/ce276d7a-c08d-11e6-9ce6-32698e89cc71.png)

  ![settings](https://cloud.githubusercontent.com/assets/15859817/22225658/03d28e78-e1cc-11e6-8bd5-cf60c7d118bf.png)

- Choose Spartanizer
![settings2](https://cloud.githubusercontent.com/assets/15859817/22225726/536282fe-e1cc-11e6-9c9b-9fe92207d256.png)

- Press Apply and then OK
- Press OK when prompt to restart

### Option 2 - Download from GitHub and Install
- Go to: https://github.com/SpartanRefactoring/Main/releases
  ![image](https://cloud.githubusercontent.com/assets/15859817/26761852/b83440fc-493f-11e7-954c-d54c4e71aea1.png)
- look for the `SpartanizeJ L1.0` release.
- Click On the "IntelliJSpartanizer.zip"
- Save the file on your disk, remember the location
- Open Intellij IDEA
- Go to File -> Settings -> Plugins -> Install plugin from disk

  ![image](https://cloud.githubusercontent.com/assets/15859817/21104064/ce276d7a-c08d-11e6-9ce6-32698e89cc71.png)

  ![image](https://cloud.githubusercontent.com/assets/15859817/21104107/f2ee4598-c08d-11e6-8a14-552dd2a3b8aa.png)

- Choose the IntelliJSpartanizer.zip
- Press Apply and then OK
- Press OK when prompt to restart

## User Guide
  Whenever a tip is suggested to your code it will be marked blue:

  ![image](https://cloud.githubusercontent.com/assets/15859817/26761892/775ef77e-4940-11e7-8c11-d47e09b08e3f.png)
- Enable tips by pressing **Alt + Enter** (for Windows / Linux users) or **Cmd + Enter** (for OSX users)
  or by clicking the yellow light bulb
  ### Leonidas Menu

  ![image](https://cloud.githubusercontent.com/assets/15859817/26761938/49a97682-4941-11e7-809d-ad4b6987c3c9.png)
  
by selecting the Leonidas menu, you can optimize your use :
- Disable / Enable Spartanization on current file.
- Disable / Enable Nano patterns
- Add the SpartanizerUtils file.
- Spartanize entire project.
- Analyze file to see all available tips!
- Spartanize an entire file
- Playground : try and spartanize your code!
- Toolbox Controller: Modify enabled tip (turn on / off a tip or some).

### Nano patterns
Some of our code transformations will change your code to methods we created.
in order for that to compile, a file named SpartanierUtils.java will be added to your project and an import will be added to your current file to make the transformation legal.
You can see the implementation of these methods inside the .java file added to your project but this is a "read only" file.

## Download as a project member
[Join us!](https://github.com/SpartanRefactoring/Main/wiki/Join-US!-IntelliJ)
  