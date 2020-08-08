Sometimes a package needs to work in multiple environments, like different python or ROS versions.
This is especially true now, when moving from ROS melodic which uses python 2 to ROS noetic which uses python 3.

To make this move more smooth for those who wish to use the package, the latest ROS package.xml format offers a unique feature:
**ROS Conditionals**

Conditionals are attributes you can attach to a dependency (and other) tags that 
disable their associated tag if they evaluate as false.
Their main strength is that they can use the value of environment variables in their evaluation, for example:
```condition
$PYTHON_VERSION == 3
```
will only evaluate to `TRUE` if the python version is 3, and would turn off their associated tag if the python version used is 2.

# Using conditionals in your system

in any dependency tag (or build_type, group_depend, member_of_group tags), add a new attribute: condition, 
and in it the condition expression.

Example:
```xml
<depend condition="$ROS_VERSION == 1">rospy</depend>
```
If ROS is one of the ROS2 distributions, this condition would be false, and thus this dependency would be turned off.
Since ROS2 replaces the rospy package with the rclpy package, we could add another tag for the alternative environment:
```xml
<depend condition="$ROS_VERSION == 2">rclpy</depend>
```
and with those two alternating conditions, we made sure some python client library is used no matter the ROS version.

## Available tokens
* comparison operators: `==`,`!=`,`<`,`<=`,`>=`,`>`.
  These operators run a string comparison between the two inputs and return `TRUE`/`FALSE`.
  For example, `A == B` yields `FALSE`, `2 < 3` yields `TRUE`, but because of string comparison, `2 >= 10` also returns `TRUE`.
* logical operators `and`,`or`.
  These operators will check the value of the expression on their right-hand side based of the value 
  they got on their left-hand side.
  For example, `1 == 1 or 0 == 1` checks whether `1 == 1`. Since that evaluates to `TRUE`, the right-hand side 
  is not evaluated and the result becomes `TRUE`.
* order tokens `(`,`)`. These go along with the operators to determine a special order of evaluation.
  This is especially useful with the logical operators.
* Environment variables. To use the environment variable `ROS_VERSION`, 
  for example, you would write `$ROS_VERSION` in the condition.
  Conditions begin with a $ sign. In the variable name you may only use alphanumerics or underscores.
* Literals. These are tokens that do not start with $ (and are not an operator). 
  Literals may only use alphanumerics, underscores, or dashes.
  
## Technical stuff
For any variable in the condition, the condition will try to replace it with the value of the 
corresponding environment variable. If no such environment variable exists, an empty string is used instead.

conditions evaluate similarly to how they evaluate in Python.
This means:
1. conditions are evaluated first and as a chain; if you have a chain of comparisons (for example `1 < 2 >= 0`), 
   each pair in the chain is evaluated alone and then all the results are combined by an AND operator 
   (in our case, TRUE AND TRUE returns TRUE).
2. conditions apply on a pair of strings as shown above, but also on pairs of booleans and even on mixed pairs.
   in boolean comparison, TRUE > FALSE, and the operators can check that.
   This allows you to create a boolean XOR operator using != or a boolean XNOR operator using ==.
   When comparing a string and a boolean, any non-empty string is strictly bigger than TRUE.
   Empty strings are equal to FALSE.
3. logical operators apply after conditions, and evaluate in a left-to-right order.
4. Logic operators usually act on pairs of booleans, but can also act on pairs of strings and mixed pairs.
   both operators will evaluate their left-hand-side first. If there is a string on the left-hand-side, 
   it will be implicitly converted to a boolean.
   The conversion is simple, if the string is empty, it becomes FALSE. Otherwise, the string returns TRUE.
5. if the left-hand-side of an OR operator evaluates to FALSE, the right-hand-side is evaluated and returned, 
   be it string or boolean. Otherwise, the operator returns TRUE.
6. If the left-hand-side of an AND operator evaluates to TRUE, the right-hand-side is evaluated and returned, 
   be it string or boolean. Otherwise, the operator will search ahead for an OR operator and apply it. 
   If no OR operator is found, FALSE is returned.
7. If the final result is a string, the condition will implicitly convert it to a boolean 
   with the rules explained before. This can be useful in adding a condition based on whether a value is defined or not.


# ROS Support and ROS Conditions

The plugin highlights conditions as if they are their own language. The highlighting scheme is configurable in its own tab.

![ROS conditional highlight settings](images/ros_cond_settings.png)

You can also edit the conditions in their own "mini-file" via the "Edit injected fragment" intention.

![ROS condition fragment editor](images/ros_cond_frag.png)

As expected with any language, when writing a condition, the plugin will match parentheses, 
suggest completion for the keywords, and suggest all known environment variables when typing a $ sign.

![variable completion in conditions](images/ros_cond_completion.png)

In addition, the plugin will annotate the condition if it is malformed and will suggest fixes.

![possible error in conditions](images/ros_cond_error.png)

The best part about the plugin's condition integration is that it toggles off all tag inspections for tags that contain 
a condition attribute that returns FALSE. These tags will also be highlighted as disabled, 
and this highlight color is also configurable.

![a toggled off condition](images/ros_cond_false.png)

Like other attributes, the plugin will suggest the attribute when applicable and check against the tag name and the 
manifest format.

![suggesting a ROS condition](images/ros_cond_suggestion.png)

It will also annotate condition attributes used in formats that do not support it and help you update 
the file to the newest format.

![condition in lower formats](images/ros_cond_format.png)