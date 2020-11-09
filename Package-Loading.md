ROS and IDEA based IDEs each have their own unique project structure they work with.
This difference leads to issues when trying to embed one's features the other.
In here we will discuss:
- the ROS project structure
- the IDEA project structure
- CLion's modifications on this project structure and how it limits ROS plugins

# the ROS project Structure

ROS utilizes several build tools (some examples are rosbuild, catkin, ament),
but they share the following:
- The basic unit of work in a ROS project is the ROS package, 
which manages the implementation of some functionality. This includes (but not limited to)
the implemented features, dependencies (rosdep), and APIs (pluginlib).
- packages can interact with "compiled packages" which are packages installed in the ROS directory,
and with other "source packages" that either share the same workspace or are explicitly specified.
- the "workspace" is a directory that has a special file telling ROS it is a workspace. 
- the workspace has a specific structure, so a package directory cannot be a workspace.
- packages cannot contain other packages, but packages can be nested in directories below the workspace.

# The IDEA project structure

IDEA has a slightly more general approach:
- The top-level unit of work is the project, which contains (or links to) everything the implementation within it needs
 to know about.
- projects contain modules, which are the implementation of the functionality. 
These are equivalent to source packages in ROS.
- modules can "depend" on libraries, which are content directories containing compiled code, 
much like ROS compiled packages.
- the project can be any directory, and it generates its own configuration files.
- moreover, the modules do not have to be within the project. Libraries also do not have to be within the project.
- however, modules need a type, and there is no "generic module".

The original solution to combining the two was:
1. create a new module type for the ROS workspace (so we don't have to deal with the module types of multiple IDEs).
2. create a module for the workspace directory, that will find all the ROS packages within it.
3. link the ROS directory to it as a library
4. that way a project can be opened anywhere, however the user likes, and the user won't have to worry about missing packages.

In fact, it works for most IDEA based IDEs like PyCharm, IntelliJ, Rider, etc.

However...

# CLion's project structure

CLion deals with C++ and CMake which complicates things. We get special limitations:
- CLion can only handle one (and ONLY one) module.
- CLion creates its own module (and type) to handle the C++ code in it.
- Having multiple modules, even from different types, completely disrupts CLion core functionality.
- CLion has a weird bug with WSLs (Windows Subsystem for Linux) where saved libraries/modules load urls within the linux part incorrectly 
(urls are started with `file://` and the linux part starts with `//wsl$`. 
Combining the two merges the slashes when loading from a file, leading to broken URLs)

Thus, the "original solution" completely cripples CLion.

Should I, the C++ developer, care about this? Yes. This will disable basic features like code completion in the IDE.

Should I, the python developer, care about this? In a way, yes.
As of August 6th 2020, there are significantly more C++ developers who use the plugin than python developers.
(3196 CLion users vs 1524 PyCharm Community and 1145 PyCharm Professional users). 
The decisions made for the plugin must respect both groups.

![Unique Downloads](images/package_loading_1.png)

# Limitations on ROS Support

To all users:
- you can choose to load your project however you want, the root project directory can be the workspace, 
a specific package, or the top of a parent package. Even src and folders parent to the workspace are ok.
However, everything outside the project is in the "workspace library" and while it helps make editing things 
inside your project easier, it will be slightly harder to modify things outside it.
- you can find the workspace library in the "External Libraries" tab where you can view the entire workspace.
- WSLs do not work with the plugin as the library urls completely break. Not sure how remote development will work.
- specifying the workspace path in the settings is important.

To CLion users:
- CMake forces the project to be the parent directory of the file you loaded.
Modern ROS build tools do not have a top-level `CMakeLists.txt` meaning a lot of the workspace will be considered external.
You can fix this by adding a "fake top-level" file that simply calls `add_subdirectory` on whatever package you are developing.
This way you have somewhat similar control to what the other IDEs give in terms of how your workspace is laid out.