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

![click Help -> Install New Software](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/installNewSoftware_clickInstallNewSoftware.png?raw=true)

Then you will need to add the IBM DTFJ Repository to the list of known repositories. To do this you should click on the "Add" button to display the "Add Repository" pop up.

![Install New Software button](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/installNewSoftware_installNewSoftwarePopup.png?raw=true)

Then in this new pop up you can enter a repository name e.g. "IBM DTFJ tool" along with the URL to the repository [http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/dtfj/](http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/dtfj/) and click "Ok".

![Add Repo Popup](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/installNewSoftware_addRepoPopup.png?raw=true)

Then check the "IBM Monitoring and Diagnostic Tools" option to indicate that the DTFJ tool should be installed and click "Next".

![Select DTFJ tool option](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/selectDTFJToolToInstall.png?raw=true)

Click Next on the Install Detail page

![Install Details Page](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/installDetailsPage.png?raw=true)

Read and agree to the License and then click "Finish" if you agree to the license agreement.

![License Page](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/readAndAgree.png?raw=true)

Wait while the software installs.

![wait for install](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/waitToInstallSoftware.png?raw=true)

Once the software is done, you may need to restart the Eclipse Memory Analyzer. Please do so.

![Restart Dialogue](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/restartMAT.png?raw=true)

# Opening and Examining the .phd file

## Open the .phd file
You can then open the phd file and examine its contents by going to the menu bar and clicking "File -> "

![Open Heap Dump](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/openHeapDump.png?raw=true)

Then in the open file dialog, navigate to the desired .phd file and open it.

![File Dialog](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/openHeapDump_fileSelection.png?raw=true)

After a quick loading screen, you should then be presented with a "Getting Started Wizard". For now accept the default selection and click "Finish".

![Getting Started Wizard](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/gettingStartedWizard.png?raw=true)

After some processing you should be presented with the "Leak Report":

![Leak Suspects Report](https://github.com/hepaces89/randomCodeRelatedStuff/blob/master/imagesForIBMHeapDumpAnalysisTutorial/leakSuspects.png?raw=true)

# Resources
1. https://wiki.eclipse.org/MemoryAnalyzer
2. http://www.ibm.com/developerworks/java/jdk/tools/dtfj.html#installation