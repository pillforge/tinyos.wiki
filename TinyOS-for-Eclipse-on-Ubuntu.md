0. Follow the instructions for [installing TinyOS command line tools on Ubuntu](wiki/Install-on-Ubuntu)

1. Install Eclipse, the C Development Tools and the Graphical Editing Framework and all dependencies:

        sudo apt-get update
        sudo apt-get install eclipse eclipse-cdt eclipse-gef

2. Start Eclipse, select "Help > Software Updates...".
   
3. You need to add a new update site, so click "Add...".

4. Enter the update site http://tos-ide.ethz.ch/update/site.xml (name: "Yeti2 Update Site") into the dialog.

5. You are now able to select the plugins to install. You should select the following entries:
   - Yet2 - Core Plugin
   - Yet2 - TinyOS NesC 1.3.x Parser
   - Yet2 - TinyOS Base Environment
   - Yet2 - TinyOS 2.x on Unix
   - Yet2 - Formatter
   - Yet2 - Refactoring
   - Yet2 - TinyOS Debugger
   - Yet2 - TinyOS Search
