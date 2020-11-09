The big selling point of ROS is that the active components can easily exchange any type of data.
This is done using **Interfaces**

# Basic overview
Since this is a core feature of ROS, they have very detailed
[documentation](https://index.ros.org/doc/ros2/Concepts/About-ROS-Interfaces/) on the subject.
They also have additional documentation on [actions](https://index.ros.org/doc/ros2/Tutorials/Actions/Creating-an-Action/).
If you are new to ROS, these pages are a good place to start.

In addition, ROS also defines a lot of commonly used messages.
You should try to use those first before defining your own message.

# Plugin Support

First, the plugin applies all interface files (`.msg`,`.srv`,`.action`). In those files:

- There is custom highlighting that you can configure from a unique tab

  ![interface custom highlighting](images/interfaces_1.png)

- even "incomplete" fields are highlighted correctly

  ![interface fragment highlighting](images/interfaces_2.png)

- You can use `Ctrl+/` to automatically convert lines into comments
- Automatic bracket pairing: when you write `[`, the plugin will add `]` automatically
- Autocompletion for message types: 
    - when writing a new field, the plugin will suggest possible values for the type. 
      This includes the primitive types which are marked in bold.
    
      ![primitive autocompletion](images/interfaces_3.png)
      
    - when there are multiple size options (like with int primitives),
      the IDE will allow you to select a size based on known options.
      
      ![primitive size selection](images/interfaces_4.png)
     
    - Autocompletion also suggests custom messages found either in the workspace or in the ROS install space.
    
      ![custom type autocompletion](images/interfaces_5.png)
    
    - The autocompletion also suggests potential packages where messages can be found.
      This can help explore the messages available on your computer.
      
      ![package autocompletion](images/interfaces_6.png)
      
- the plugin also suggests possible names for new fields based on the type of the field.

  ![field name autocompletion](images/interfaces_7.png)
  
- every custom message type can be refactored, meaning you can automatically change both the message name and 
  whatever uses it to a new name. That can be invoked by `Shift+F6` on a custom type.
  The plugin will suggest possible new names based on existing information.
  
  ![field type refactoring](images/interfaces_8.png)
  
- Similarly, field names also have this refactoring feature

  ![field name refactoring](images/interfaces_9.png)
  
- Messages can also be moved around freely, 
  as the plugin will automatically change whatever is referencing the message so that the reference remains intact.
      
- Annotations on messages:
    - The plugin will annotate any segment of code that causes some error in message generation and explain the issue
    
      ![field error annotation](images/interfaces_10.png)
      
    - All annotations also have a fix that can be activated by `Alt+Enter` and choosing an option.
      
      ![field error quickfix](images/interfaces_11.png)
      
    - Inspections act the same, but only show warnings, not actual errors. These give helpful suggestions on how to
      improve the interface you are defining.
      
      ![field inspection and warning](images/interfaces_12.png)
      
    - Inspections also have an inspection menu where you can enable/disable them, and sometimes change their behavior.
      
      ![inspection menu](images/interfaces_13.png)
    
    - One of the more useful annotations is "Message not found", which indicates that the message referenced does not exist.
      The annotation also has a fix that automatically creates a message with that name.
      When called, a new dialog window opens where you can change the details according to your needs.
      The dialog window also checks the validity of the new message name, as well as additional inspections.
      
      ![new message dialog](images/interfaces_14.png)