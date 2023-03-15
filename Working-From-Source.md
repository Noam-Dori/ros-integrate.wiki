Below is a guide on how to install the development version of this plugin. This is the cutting edge of the plugin,
and is usually further ahead than the released version.

# Guide - Install ROS Support from Source

1. Get Java SDK 17.

   If you already have a JetBrains IDE installed, you should already have Java 17 ready to go.
   If not, [install it](https://www.java.com/en/download/help/download_options.xml)
   You can check if you have java by running `java -version`.

2. Download ROS Support.

   You can either do it via git using `git clone https://github.com/Noam-Dori/ros-integrate.git` or you can [download the .zip file](https://github.com/Noam-Dori/ros-integrate/archive/master.zip).
   If you want, you can check the main page for downloads of the other branches.
   unzip the download somewhere.

3. Build the plugin via gradle

   open a terminal and cd to the directory of the unzipped/cloned repository. Then, run
   - Windows:
     `gradlew buildPlugin`
   - Linux/Mac:
     `./gradlew buildPlugin`
   
   This will create a bunch of directories, and in one of them is the built plugin file.

4. Install the plugin in the IDE or run the plugin provided one
   
   If by chance you don't have an IDE at all, you can run `gradlew runIde` and it will run a new IDE instance for you.
   
   If you properly installed a JetBrains IDE, run it.
   Open your settings and go to the **"Plugins"** tab. in the top bar of the tab you will find a gear icon 
   (right beside **"Installed"**)
   Click on it, and a menu will open. Click on **"Install Plugin from Disk..."**. This will open a navigation menu.
   Navigate to the plugin directory you downloaded and built beforehand. From there, go to `build/distributions`, 
   and choose the .zip file with the highest version.
   
   The IDE might tell you to restart the IDE. If it does, restart the IDE to activate the plugin.

If you did everything correctly, you should have the latest version of ROS support running on your IDE.

# Guide - Editing the source code

1. get ROS support

   Follow steps 1 and 2 from the installation guide (above).

2. open the code in your editor
   
   open the project using an IDE (or editor) that supports gradle projects. IntelliJ IDEA is optimal.

You can now access the code of any component of the plugin.

a quick guide:
- to change the IDE you open when using `gradlew runIde` edit the "version" attribute in the "intellij" code block.
  you can read the available options [here](https://github.com/JetBrains/gradle-intellij-plugin/blob/master/README.md#intellij-platform-properties).
- package names can give you a fairly good idea over what feature they implement. For example, the package 
  `ros.integrate.pkg.xml` is responsible for package.xml files.
- the "gen" directory contains generated files. No point in changing those. Change the files that generate them instead.
- the top-level plugin.xml file if located in resources/META-INF/plugin.xml which imports xml files in resources/pluginXml