This describes how to configure PyCharm and set up a new Fusion 360 project.

**Note: An add-in is now required to be installed in Fusion for debugging/running to work. See [here](https://github.com/JesusFreke/fusion_idea_addin/wiki/Installing-the-add-in-in-Fusion-360) for more information.**

1. Install PyCharm 2021.3.2 or later
1. Open PyCharm, and on the welcome screen select Configure (bottom right corner)->Plugins
1. Click on the "Marketplace" tab and search for "Fusion 360 Scripting" and install the plugin
1. Once installed, restart PyCharm to activate the changes
1. Once it restarts, on the PyCharm welcome screen, choose "New Project"
1. On the "new project" screen:
    1. Enter the path where you want the new project created
    1. Expand the "Project Interpreter" drop down
    1. Select the "Previously configured interpreter" option
    1. Press the "Add Interpreter" dropdown next to the "Interpreter" option and select "Add Local Interpreter"
    1. In the "Add Python Interpreter" dialog
        1. Select the "System Interpreter" option on the left.
        1. Expand the "Interpreter" drop down, and choose the interpreter with the orange 'F' (Fusion) icon. The path should be located in the local Fusion 360 installation directory
        1. Click "OK" to create the new interpreter
    1. Click on the "Create" button at the bottom of the dialog
1. The main PyCharm interface should open with your new project
1. Go to File->Settings->Languages & Frameworks->Fusion 360 and check the "Fusion 360 Support Enabled" checkbox.
1. Ensure the "Fusion 360 Executable" field is properly populated with the path to the Fusion360.exe executable.
1. Click "OK" to apply the changes and exit the settings screen.
1. In the "Project" pane on the left, right click on the project folder and select "New->Python File" and enter a filename. For example "helloworld.py"
1. Copy and paste the following script:
    ```python
    import adsk.core, adsk.fusion
 
    def run(_):
        print("hello world\n")
    ```
1. Start Fusion 360 if it hasn't already started
1. Install the fusion_idea_addin in Fusion 360 ([instructions](https://github.com/JesusFreke/fusion_idea_addin/wiki/Installing-the-add-in-in-Fusion-360))
1. Right click in the editor pane in pycharm, and select "Debug in Fusion 360" from the context menu (it may be under the "More Run/Debug" entry)
1. If you get an error like `Cannot run [project] on '<default>'`, look for the run configuration dropdown in the toolbar. Expand that toolbar and select the fusion process from the list of execution targets.
1. In order to prevent arbitrary programs from launching scripts in Fusion 360, you must confirm the initial
attempt to run/debug a script. Fusion 360 will show a dialog asking for a hash of PyCharm's public key.
![image](https://user-images.githubusercontent.com/106383/79055583-f75bf880-7c02-11ea-8297-517d77dd4959.png)
1. Copy the public key hash from PyCharm's console and enter it in the dialog.
![image](https://user-images.githubusercontent.com/106383/79055858-355a1c00-7c05-11ea-818f-31222cd60592.png)
1. The script should run in Fusion 360, and you should see output similar to the following in the "Console" pane
    ```
    Public key hash: 60DDDD8629935CB98BEF1FA8A4EA20966D2D323E
    Attaching to Fusion 360 process with PID=20972
    Connected to pydev debugger (build 201.6668.115)
    hello world

    Server stopped.
    ```
1. Now add a breakproint on the `print("hello world\n")` line, right click and select `Debug in Fusion 360`
1. The script should immediately start in Fusion 360 and PyCharm should enter debug mode, with execution paused at the breakpoint. At this point, you can debug as per usual. 
