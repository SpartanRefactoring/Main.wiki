## User Guide
  Whenever a tip is suggested to your code it will be marked blue:

  ![image](https://cloud.githubusercontent.com/assets/15859817/26761892/775ef77e-4940-11e7-8c11-d47e09b08e3f.png)
- Enable tips by pressing **Alt + Enter** (for Windows / Linux users) or **Cmd + Enter** (for OSX users)
  or by clicking the yellow light bulb
  ### Leonidas Menu

  ![image](https://user-images.githubusercontent.com/15860047/27688277-b4b079c6-5ce2-11e7-9bd5-3d3576a9a29f.png)
  
by selecting the Leonidas menu, you can optimize your use :
- **Disable / Enable Spartanization on current file**
- **Disable / Enable Nano patterns** - information about them can be found Nano patterns can be found [Here](https://github.com/SpartanRefactoring/Main/wiki/IntelliJ-Nano-Patterns)
- **Spartanize current file**
- **Playground** - An environment you can test the spartanization rules without affecting your project files!
upon clicking this option, a window similar to this will open:

![image](https://user-images.githubusercontent.com/15860047/27726949-20e1f2d0-5d85-11e7-8620-a595e31a7237.png)

Using this feature you can test the plugin behavior on code examples. Let's see one!
Say you want to test the Leonidas plugin behavior on this code:
`if(!(!(true))){
	s.equals("hello");
}`
Paste the code in the Input window:

![image](https://user-images.githubusercontent.com/15860047/27728168-e6a15304-5d89-11e7-8c29-7a356efe79aa.png)


By pressing Spartanize Once, the plugin will spartanize the first later of the code, giving this result:

![image](https://user-images.githubusercontent.com/15860047/27728229-1fb48eae-5d8a-11e7-93e6-043f1fe9d201.png)

If you want to see the code after all Spartanization phases, press the Recursive Spartanization. your result will be:

![image](https://user-images.githubusercontent.com/15860047/27728305-53e8a304-5d8a-11e7-9695-e577fe0ba42c.png)

You can also use the Step button to see each and every step of spartanization process on your code example!

- **Toolbox Controller** - Here you can customize your plugin by choosing the tippers you want to be notified on and those you rather not to apply. Also, you can customize some of our tippers to your own style!
Using this feature you can check / uncheck the tippers you want to get notified about:

![image](https://user-images.githubusercontent.com/15860047/27727573-b616e7e6-5d87-11e7-835f-d69dd95571b6.png)

when moving your cursor over a tipper in the list, an example of the tipper's behavior will be presented on the right side of the window, as seen in the above image.

By pressing Apply or OK, the changes will be saved and the plugin will be updated according to your choices.

Also, the controller allows you to change the behavior of some of the tippers.
Double clicking the "MethodDeclarationChangeSingleParameterToCent" a new window will be opened:

![image](https://user-images.githubusercontent.com/15860047/27727709-5719994a-5d88-11e7-87e1-fff71d87ca56.png)

Here you can play with the tipper's properties, to make it work in your own style.
For example:

![image](https://user-images.githubusercontent.com/15860047/27727779-98867ae2-5d88-11e7-9ea9-60e655848e2f.png)

For these changes, the tip will change the parameter of a method with a single parameter to "banana" if and only if:
1. the method isn't "main" method
2. the method parameter name isn't already "banana" or "apple"
3. the method is a private and a static method.
4. the method's body doesn't contain any "banana".

Notice, that currently this is the only tipper available for edditing, developers can easily add this feature to more tipper!


- **Spartanize entire project**
- **Add SpartanizerUtils file** - by adding this file to your project, you can use our Nano-patterns tippers (information about them can be found [Here](https://github.com/SpartanRefactoring/Main/wiki/IntelliJ-Nano-Patterns))
- **Add New Tipper** - Add your own tippers to the plugin using Leonidas language. (information about the language can be found [Here](https://github.com/SpartanRefactoring/Main/wiki/IntelliJ-How-to-Write-Leonidas-Tippers))

![image](http://i.imgur.com/tHdHQY9.png)

Using the **Add Tipper** window you are able to create new tippers and specify their:

* Name - The name of the tipper which will be displayed in the Controller.
* Description - A description of the tipper which will be displayed when spartanazying a piece of code.
* Matcher and Replacer templates - Templates written in the Leonidas language (see [here](https://github.com/SpartanRefactoring/Main/wiki/IntelliJ-How-to-Write-Leonidas-Tippers)) that specify the structure a piece of code needs to meet in order to be spartanized by this tipper, and the result of the spartanization process.
* Constraints - Constraints written in the Leonidas language (see [here](https://github.com/SpartanRefactoring/Main/wiki/IntelliJ-How-to-Write-Leonidas-Tippers)) that need to be met in order for the code to be spartanized bu this tipper.

After you finish writing the tipper, click the on the **Save** button to add the tipper to the system. If there were any errors parsing the tipper, an error message will be displayed and you will have an option to fix the tipper.

The following example shows the completed form of a tipper that replaces any assignment of the form `x = 5;` with `x = 50;` for any variables that start with `xxx`:

![image](http://i.imgur.com/YiQP5aU.png)

- **Analyze File** - find out what tippers are available for the current file your'e working on and jump right to them!

Using this feature you can see all available tippers in the file your'e working on.
For example:

![image](https://user-images.githubusercontent.com/15860047/27728556-0cbc4750-5d8b-11e7-9cce-c52dcd0b3d08.png)

You can see every tipper available in your file. Double click one of the tippers to jump right to the line where the tipper can be applied!

