# 0.1.6
This update extends the basic package.xml functionality added by version 0.1.5 with things like:

- dependencies on specific versions of a package:
  - smart autocompletion of version range attribute names
  - some value autocompletion
  - invalid or conflicting version values are annotated as errors with fixes
  - other inspections that point out various dependency versioning issues with fixes
- full `<export>` support:
  - autocompletion for the tag itself as known sub-tags
  - annotations for badly formed sub-tags (like a non-empty tag, duplicate, etc.) with fixes
  - deprecation tag causes any packages that depends on the marked package to be marked via an inspection
  - several inspections to make sure the `<metapackage>` tag is used correctly
- Basic format 3 features:
  - the documentation type of licenses is now configurable; you can choose between the official documentation 
    and the simplified documentation.
  - autocompletion for license file attribute in format 3, and an annotation (with a fix) if the license requires a file.
  - the value of the license file can be `Ctrl+Click`ed to jump to the file.
  - version tag has autocompletion for the compatibility attribute
  - compatibility value also has basic autocompletion
  - compatibility has inspections to check validity (with fixes)
  - use of format 3 features in lower formats is pointed out an inspection which also suggests upgrading the manifest.
- ROS conditions:
  - autocompletion for the condition attribute
  - custom highlighting conditions, as well as its own file type
  - parentheses matching
  - logic operator autocompletion
  - variable suggestion when typing "$"
  - several annotations to ensure validity of condition along with fixes
  - if a tag contains a condition that evaluates as false, the tag will be grayed out.
    Annotations will also be toggled off.
- group tags:
  - autocompletion of `member_of_group` and `group_depend` tags
  - annotations for empty or duplicate tags, with fixes
  - `Ctrl+Click`-ing the value of these tags will show other tags linked to them.
- new annotations for package.xml files in general
- bug fixes, specifically targeted at making sure the plugin model does not crash for CLion users

# 0.1.5
This update brings in package.xml into the ROS project model.

The following features were added to properly support package.xml files:

- checks for missing tags from the manifest (name, description, license, etc.) with fixes
- the ability to include/exclude package.xml files from indexing
- checks for badly formed tags or duplicates with fixes
- inspection for an outdated version and the ability to upgrade your manifest version
- licenses can be `Ctrl+Click`-ed to get the documentation for the license
- url tags can also be `Ctrl+Click`-ed to jump to the actual website
- tag name completion (such as depends, etc.)
- completion for common licenses
- completion of attribute names inside tags that support them
- completion and navigation to known packages from dependency tags.
- suggestion for packages or rosdep keys as the value of dependency tags

# 0.1.4
This update adds support for source package indexing, in workspaces and in separately included packages.

Other features include:
- extension of ROS Settings menu (and path list features within its GUI)
- workspaces outside the project
- fixed parsing of `*.msg` files
- the ROS library is visible in the "External Libraries" tab
- QoL changes like autocompletion cleanup, better searches, etc.
- fixes for bugs and IDE freezes.

This is the first update to be documented in the wiki.

# 0.1.3
This update introduces key features like the ROS Settings tab and support for "compiled ROS packages"
(like roscpp or dynamic_reconfigure), 
allowing for deeper understanding of messages in the project.

This update upgrades the package model and adds a new configuration tab:
- Special configurations for ROS and the plugin can be changed from the "ROS Settings",
  available from the settings menu under **Language and Frameworks**
- the plugin scans the ros home (i.e `/opt/ros/${ROS_VERSION}`) for packages.
  The plugin will try to guess your ROS path, but you can specify it manually in the ROS settings.
- more inspections for packet files

# 0.1.2
This update introduces packages and actions to the plugin model.

Packages are ROS packages: basic units that contain messages, source files, etc. that have some specific function.
As a result, the plugin now supports:
- `*.action` files as packet files
- completion for package name in packet files.
- Completing message names will append/remove the package prefix if necessary
- refactoring support for package names (which will rename package prefixes and package directory)
- move refactoring support

For now, the plugin only finds packages present within the project.

# 0.1.1
A small update that adds:
- support for `*.srv` files as packet files (along with .msg)
- proper highlighting and annotations for "incomplete" fields in messages, called fragments.

# 0.1
The first released version of this plugin.

Initially, the plugin only supported `*.msg` files, but with the following features:
- custom highlighting that can be customised
- turn a line into a comment via `Ctrl+/`
- refactoring support when renaming a message type
- jump-to-definition via `Ctrl+Click`
- autocompletion for builtin types as well as custom defined message types
- bracket completion
- a bunch of annotations
- each annotation or inspection also comes with a fix