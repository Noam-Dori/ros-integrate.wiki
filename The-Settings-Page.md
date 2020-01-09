The settings page, found under `Settings->Languages & Frameworks->ROS`, 
provides all configurations modifiable by the user for the plugin. 
Most of these configurations are set automatically by the plugin, but it can be useful to know more about them. 
Each IntelliJ project has its own ROS Settings page.
# General Layout
![settings in 0.1.5](images/settings_0.1.5.png)
The settings page is made of multiple sections with several types of fields:

## Path
![path field](images/path.png)
path fields are a text component that contains a global path to a specific resource, usually a folder.
These fields can be modified in two ways:

1. Directly changing the text component. This changes the path to whatever you wrote, 
but there will be no validation that the file is valid.
2. Choosing the path using the resource chooser. To open the chooser, 
click on the ![... button](images/advanced.png) button. This will open the following dialog:
![choose folder menu](images/chooser.png)
from there you have multiple ways to find the disk resource you are looking for.

## Path List
![path list field](images/path_list.png)
path fields are also text component, but their text component represents multiple paths. 
This field component is built of multiple paths. Each entry is split from the other paths by a colon. 
The Plugin can detect the special colons used in windows drives.
There are 3 ways to modify path lists:

1. Directly changing the text component itself. This behaves exactly like the text component, 
but this time will parse the text into multiple paths. There are no validations for direct modifications.
2. Using the list editor. To open the list editor click on the ![... button](images/advanced.png) button. 
This will open the following dialog:
![list dialog](images/list_editor.png)
Using this dialog you can add and remove entries using ![+ button](images/add.png) and ![- button](images/remove.png) respectively, 
but you can also use ![duplicate button](images/duplicate.png) to duplicate existing entries. 
However, there is a bug where you need to unselect and then reselect an entry to access the ![- button](images/remove.png),
![duplicate button](images/duplicate.png),![browse button](images/browse.png) actions. 
This component takes care of the list part but will not validate each entry in the list.

3. Using the resource browser within the list editor. For each entry in the list editor, 
you can browse the resource using the same browser used for the path fields. To use it, 
select an entry and click on the ![browse button](images/browse.png) button. 
This will open the same dialog and offer similar capabilities.

# Section: Environment

# Section: Plugin Specific