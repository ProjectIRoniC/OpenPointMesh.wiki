API documentation is written using [Doxygen style commenting](https://www.stack.nl/~dimitri/doxygen/manual/index.html) in source code.  Doxygen has a very rich documentation explaining [How to Document Code](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) using [Special Commands](https://www.stack.nl/~dimitri/doxygen/manual/commands.html) many containing examples.  When contributing to documentation the following guidelines should be considered.

Where should comments blocks be placed:
* Generally comment blocks should be placed before the piece of code it describes
* File comment blocks should be at the top of the file as it is the file header
* Functions, data structures and macros should have the comments before their implementation so when any change occurs to their functionality, the documentation can be easily updated as well
* Data members can have comments immediately after they are declared for code readability

**Avoid** adding the following to documentation:
* Some information is pulled from the source code directly, but there are commands for every part of the documentation that Doxygen creates. These commands are supplied as a way for it to create documentation for languages that are not supported. Commands such as `@private`, `@public` are generally redundant and will clutter source code.
* Some information is also pulled through the source commits. As such we should avoid adding `@author` and `@date`

Every **File** should have at a minimum:
* `@file` followed by the name of the file
* `@brief` a brief description of the file
* `@bug` any known bugs, if none are know put `No known bugs`

Every **Function**, **Data Structure**, and **Macro** should have at a minimum:
* `@brief` a brief description
* `@details` a more detailed description
* `@pre` any preconditions if they exist
* `@param` any parameters used if they exist
* `@return` expected return values

Helpful commands we should use where appropriate:
* `@example` having a simplified example of how to use classes and methods makes it easier for developers to modify/debug existing code and also allows others to learn how they can use the code in their own applications
* `@todo` information from this command also populates in a cross reference file to allow easy viewing of what needs to be done in the source code