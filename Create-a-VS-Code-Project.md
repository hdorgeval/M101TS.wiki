Go to your documents folder and create a new folder named **MeanAppProjects**  
In **MeanAppProjects** create a sub folder named **M101JS**

**M101JS** will be be your project folder.

Right-click on the **M101JS** folder and select **_Open With Code_**.

Congratulation! You have created your first empty project.

Within VS Code, select the menu **_View_** -> **_Command Palette..._**

Then in the command prompt text box, start typing the word **command**.

In the suggestion list, you should see : **Open New Command Prompt**.

Click on  **Open New Command Prompt**. 

Leave this Command Window opened. 

this Command Window will be referred as the project's Command Window in the next wiki pages.

You now need to create a **package.json** file at the root of the project's directory.

**package.json** is a file that contains meta-data about your project. It describes all dependencies you need to run your future App and all dependencies you need to enhance your development experience. This file is similar to a .NET .csproj in Visual Studio 2015.

To create this file, go to the project's Command Window and type: _**npm init**_

This command will prompt you for: 
* the name of your project
* the version of your project
* the description of your project
* the entry point of your project
* the test command
* the git repository
* the keywords
* the author
* the licence
* Is this ok? (yes)

Type Enter for each prompt (maybe you will have to type a new name for your project if the Project's folder name contains capital letters): all these metadata can be changed in VS Code at any time.

Go back to Project's VS Code Window and notice that the package.json file has been automatically imported in the project Explorer pane. Click on the package.json file in the Explorer pane to show/edit this file.

Next steps will consist of installing all dependencies that you have to rely on within VS Code in order to build a MEAN App.
 

