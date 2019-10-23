This describes how to configure PyCharm and set up a new Fusion 360 project.

1. Install PyCharm 2019.2 or later
1. Open PyCharm, and on the welcome screen select Configure (bottom right corner)->Plugins
1. Click on the "Marketplace" tab and search for "Fusion 360 Scripting" and install the plugin
1. Once installed, restart PyCharm to activate the changes
1. Once it restarts, on the PyCharm welcome screen, choose "Create New Project"
1. On the "new project" screen:
    1. Enter the path where you want the new project created
    1. Expand the "Project Interpreter" drop down
    1. Select the "Existing interpreter" option
    1. Press the three dots next to the "Interpreter" option
    1. In the "Add Python Interpreter" dialog
        1. Select the "System Interpreter" option
        1. In the Interpreter field, select the python executable that is bundled with Fusion 360. It will be at a path like `C:\Users\<user>\AppData\Local\Autodesk\webdeploy\production\<guid>\Python\python.exe`. There may be multiple guid folders under Autodesk\webdeploy\production. You'll have to search through them to find the current one. Typically only 1 will have Python\python.exe, the rest will be empty or mostly empty.
        1. Click "OK" to create the new interpreter
    1. Click on the "Create" button at the bottom of the dialog
1. The main PyCharm interface should open with your new project
1. Go to File->Settings->Languages & Frameworks->Fusion 360 and check the "Fusion 360 Support Enabled" checkbox.
1. Ensure the "Fusion 360 Executable" field is properly populated. It should be the path to the Fusion360.exe executable.
1. Click "OK" to apply the changes and exit the settings screen.
1. In the "Project" pane on the left, right click on the project folder and select "New->Python File" and enter a filename. For example "helloworld.py"
1. Copy and paste the following script
    
    ```python
       import adsk.core, adsk.fusion

       def run(_):
         print("hello world")
    ```
1. Start Fusion 360 if it hasn't already started
1. Right click in the editor pane in pycharm, and select "Debug in Fusion 360" from the context menu
1. The script should run in Fusion 360, and you should see output similar to the following in the "Console" pane
```
C:\Users\<User>\AppData\Local\Autodesk\webdeploy\production\<guid>\Python\python.exe C:\Users\<user>\.PyCharmCE2019.2\config\plugins\fusion_idea\scripts\inject.py --script C:\Users\<user>\projects\untitled\helloworld.py --pid 16308 --debug 1 --port 62617
Connected to pydev debugger (build 192.6817.19)
Attach finished successfully.
hello world

Process finished with exit code 0
Server stopped.
```
