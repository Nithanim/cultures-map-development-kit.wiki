# Syntax highlighting

The simplest feature is syntax highlighting for easier reading of the commands.

# Error checking

Simple error checking is in place, recognizing spelling mistakes of commands or missing parameters.

![](features/error_basic.png)

<!--
Some advanced checks are in place, preventing hard to find mistakes. For example, ensuring that the vehicle is defined that `attachtovehicle` refers to:

![](features/error_advanced.png)
-->

# Behaviours
Behaviours of humans are displayed in a readable format.

![](features/behaviours.png)

A helper is also available to easily edit the value. It appears as yellow light bulb when positioning the text cursor on it.

![](features/behaviours_edit.png)

# Hover

Hovering over a command shows the documentation. This includes a short description and possible pitfalls or help for correct usage. Additionally, parameters and their documentation are listed.

![](features/hover.png)

# Signature help

Remembering and filling out the parameter in the right order can be difficult. Signature help (ctrl + shift + space) supports you by telling you the name of the parameter on the current text cursor position. Documentation for it is shown directly below.

![](features/signature.png)

# Completion

Command completion is available (ctrl + space) which takes the current category into account.
Partial completion is also possible suggesting only commands that start with the already typed string. Additionally, documentation for the command is shown.

![](features/completion_command.png)

Completion is also available for goals and results, showing the different options including documentation.

![](features/completion_goal.png)
