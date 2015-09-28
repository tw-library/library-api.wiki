1. Before even importing the project, install the lombok plugin in the IDE. Go to Intellij IDEA > Preferences > Plugins > Browse Repositories. Search for lombok plugin, install it and restart the IDE.

2. Now, import the library-api project by selecting its root folder.

3. In the next window, select the "Import project from external model" and choosee Gradle. (This is important and it is not the default option)

4. On the next window, select the AUTO-IMPORT checkbox (not default) and Gradle JVM 1.8 (if you don't have this version, you need to download it). The other option that should be taken in this window is usually the default: Use default graddle wrapper.

5. With the project opened, go to IntelliJ Idea > Preferences > Build, Execution, Deployment > Compiler > Annotation Processors and select Enable annotation processing

6. Again in the workspace, go to File > Other Settings > Default Setings and select Build, Execution, Deployment > Compiler > Annotation Processors and select Enable annotation processing.

PS: This is a collaborative step-by-step, any suggestions or increments are very welcome. 
Please let us know if you are having any problems during the steps or after them.