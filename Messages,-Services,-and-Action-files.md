The core component of the communication module of ROS is the messaging infrastructure, built on messages, 
services, and actions. In here, we will explore how the plugin treats these objects.

# Basic overview
Messages, Services, and Actions are the objects ROS uses to transfer information between its components (nodes).

The basic building block is the [message](http://wiki.ros.org/Messages). it acts like a struct, containing any number of fields that can be either
a primitive object (boolean, number, string), another message object, or a list/array of objects (primitive or message).
This allows a hierarchy of message that each use another.

[Services](http://wiki.ros.org/Services) act like a "double message": 
they have two parts (request and response) that act exactly like messages.

A lesser known "packet" type object is the [action](http://wiki.ros.org/actionlib). 
It is a more complex service that allows constant feedback on the progress of the action requested.

A ROS user can use predefined messages or define new messages,services,or actions to use.
The files used to define what they contain are .msg,.srv,.action files.
Last, here is an example for code going inside one of these (this is specifically a condensed `std_msgs/Header.msg`):

```rospkt
uint32 seq      # a sequence identifier for the message. This increments by 1 for each message sent.
time   stamp    # a timestamp for the message being sent. 
                # Contains both a second value and a microsecond value.
string frame_id # an identifier for the axis of reference (that is, where is its 0 coordinate?)
```

# Plugin Support

Since this plugin started from supporting .msg files, there is much support added to them, some more trivial than others.
Here are all the features currently added to the plugin listed, with explanations on the more complex ones after

* TBC