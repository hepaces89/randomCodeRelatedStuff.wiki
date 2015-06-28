# Prerequisites and Setup

This tutorial assumes that you are on a Windows machine and already have an IBM JRE heap dump file (.phd) to analyze.

## Install the Eclipse Memory Analysis Tool

To analyze this file you will need to install the Eclipse Memory Analysis tool from [https://eclipse.org/mat/downloads.php](https://eclipse.org/mat/downloads.php)

After downloading the tool, unzip the zip file to your hard drive.

Once the folder has been successfully unzipped, open the unzipped folder.

If your folder contains a "mat" folder, open that folder until you can see the "MemoryAnalyzer.exe" file.

![MemoryAnalyzer.exe file in folder](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/unzippedFolder.png?raw=true)

Double click the "MemoryAnalyzer.exe" file to start the tool. Once the program has started you should see something like this:

![Eclipse Mat Startup Screen](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/eclipseMemoryAnalyzerStartupScreen.png?raw=true)

## Install IBM .phd heapdump reading capabilities

In it's current state the Eclipse Memory Analysis Tool is unable to open IBM .phd heap dump files. To add this capability you need to install IBM DTFJ tool into the Eclipse Memory Analysis Tool.

To do this you will need to bring up the software installation popup by going to the menu bar and clicking Help -> Install New Software...

Then you will need to add the IBM DTFJ Repository to the list of known repositories
# Resources
1. https://wiki.eclipse.org/MemoryAnalyzer
2. http://www.ibm.com/developerworks/java/jdk/tools/dtfj.html#installation