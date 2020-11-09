The settings page, found under `Settings->Languages & Frameworks->ROS`, 
provides all configurations modifiable by the user for the plugin. 
The plugin sets most of these configurations automatically, but learning about these configurations can be helpful. 
Each IntelliJ project has its own ROS Settings page.
# General Layout
![settings in 0.1.5](images/the_settings_page_1.png)
The settings page is made of multiple sections with several types of fields:

## Path
![path field](images/the_settings_page_2.png)
path fields are a text components that contain a global path to a specific resource, usually a folder.
These fields can be modified in two ways:

1. Directly changing the text component. This changes the path to whatever you wrote, 
but there will be no validation that the file is valid.
2. Choosing the path using the resource chooser. To open the chooser, 
click on the ![... button](images/common/advanced.png) button. This will open the following dialog:
![choose folder menu](images/the_settings_page_3.png)
from there you have multiple ways to find the disk resource you are looking for.

## Path List
![path list field](images/the_settings_page_4.png)
path fields are also text component, but their text component represents multiple paths. 
This field component contains of multiple paths. Colons act as delimiters between these entries. 
The Plugin can detect the special colons used in windows drives.
There are 3 ways to modify path lists:

1. Directly changing the text component itself. This behaves exactly like the text component, 
but this time will parse the text into multiple paths. There are no validations for direct modifications.
2. Using the list editor. To open the list editor click on the ![... button](images/common/advanced.png) button. 
This will open the following dialog:
![list dialog](images/the_settings_page_5.png)
Using this dialog you can add and remove entries using ![+ button](images/common/add.png) and ![- button](images/common/remove.png) respectively, 
but you can also use ![duplicate button](images/common/copy.png) to duplicate existing entries. 
However, there is a bug where you need to un-select and then reselect an entry to access the ![- button](images/common/remove.png),
![duplicate button](images/common/copy.png),![browse button](images/common/browse.png) actions. 
This component takes care of the list part but will not validate each entry in the list.

3. Using the resource browser within the list editor. For each entry in the list editor, 
you can browse the resource using the same browser used for the path fields. To use it, 
select an entry and click on the ![browse button](images/common/browse.png) button. 
This will open the same dialog and offer similar capabilities.

# Section: Environment

This section takes care the ROS environment used at the core of the plugin for finding everything needed for the plugin to function.

## ROS Path
*Added in 0.1.3*

This is the path to the root of the installed ROS directory.
This path is usually `/opt/ros/<version>` but people have different settings, thus, the directory could be installed elsewhere.
The environment variable `$ROS_ROOT` sets the value of this field automatically.
However, the two are not the same: ROS Path is the grandparent of the ROS root, 
which points to the cmake of the core ROS package. Running the command `source /opt/ros/<version>/setup.bash` sets this value, which usually happens in the `.bashrc` file.
If this value is empty, the IDE will not be able to locate any installed ROS package.

## Workspace path
*Added in 0.1.4*

this is the path to your catkin workspace, the root folder containing all ros packages, build files, etc. 
It is the direct parent of a hidden file called `.catkin_workspace`.
This path field does not use any environment variable, but rather searches for a folder that contains a `.catkin_workspace` file within the project.
If the project does not have such a file, the plugin will try to guess where it is (and potentially fail). 
You will then need to set it manually as well.

## Additional Package Paths
*Added in 0.1.4*

This is a colon-separated list of paths to all ROS packages outside of the workspace. 
As of ROS kinetic, it is bad practice to use additional sources outside of the workspace, 
even though the feature is still available.
Additional package paths uses the environment variable `$ROS_PACKAGE_PATH` and subtracts the workspace path and ros path from it.
This path list field is optional, and can be left empty.

# Section: Plugin Specific

This section contains configurations that are used for specific functions of the plugin and do not exist outside of it.

## Excluded XML Files
*Added in 0.1.5*

This is a colon-separated list of paths to potential package.xml files that you wish to not be considered ROS package XML files.
This can be used to tell the plugin which folders are NOT ROS packages.
You can either modify this list manually or use the intentions in each package.xml file to automatically add/remove files from this list.

## License Details Preference
*Added in 0.1.6*

This dictates what information you will get when CTRL+Clicking a license in the package.xml file or choosing to open it in the browser.
There are two options: Summary, and Official.

**Summary** will link you to visual outline of the license, courtesy of [tl;drlegal](https://tldrlegal.com/).
This can help you get the basic idea behind the dos and don'ts of the license.

**Official** will link you to an official trusted source of the license. For open source licenses, this will be the
[open source initiative](https://opensource.org/). These sites will contain the full text of the license.
If you want to be sure you are not violating the license, you should use the official text of the license and not its summary.

The summary option is on by default.