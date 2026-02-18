
# Introduction
You can append a new supporting file type of AFTViewer on your own.

To Do that,
1. Create a new lib-file.
1. run `aftviewer-libinstaller LIBFILE [ext1 ext2 ...]`.

The details are in the following.

# 1. Create a new lib-file
This file is a module dynamically loaded when the file type is specified.  
The new file type name is the same as the lib-file name.
This file should include a `main` function and `add_args`.
You also need to create a `show_help` function to display the file type specific help message.

## main function

This function defines the behavior of the file type.
You can write this function as you like if the arguments are defined correctly,
but you can use some functions that are used in the default libraries.
See [[API reference page|API-reference]] for available functions.

**Parameters**
- path: pathlib.Path  
    The path to the target file.
- args: argparse.Namespace  
    The arguments given by the command line.
    Attributes of this variable depends on the file type.
    See the following [add_args function](#add_args-function) section for
    more information and [[args|API-reference#Args]] for default-used arguments.

**Return**
- int  
    This returned value is used as the exit status.
    There are no strict rules for the exit status of aftviewer, but basically I use  
        0: success  
        1: file not found  
        2: Invalid input  
        3: failed to load library


## add_args function

This function defines the optional arguments used in this file type.
Note that available attributes of `args` passed in the main function
should be specified in this function except `file` and `type`.  
To add default attributes, `add_args_*` functions are provided.
See [[API reference page|API-reference]] for details.

**Parameters**
- parser: argparse.ArgumentParser  
    The parser which optional arguments will be added.

**Return**
- None


## show_help function

This function shows the file type specific help message.
`help_template` function in [[API reference page|API-reference]] provides a help template.

**Parameters**
- None

**Return**
- None

## Interactive mode

I append some explanation to use `--interactive` and/or `--interactive_cui` mode.
To use these modes, you need to define additional functions, called `show_func` and `get_contents`.
These functions are passed as arguments of `interactive_view` and/or `interactive_cui` functions.
See [[API reference|API-reference]] for details.

### show_func

This function defines how to show the item in the file.

**Parameters**
- cpath: str  
    A path to the item (not the file).
- \*\*kwargs: dict  
    A keyword argument.
    Possible keywords are the following.
    - "cui": Bool  
        True if this function is called from `interactive_cui` mode.
    - "system": Bool  
        True if this function is called from `interactive_cui` mode with the system-open key.
    - "stdscr": curses window  
        The main curses window of AFTViewer interactive CUI mode.
        This is the same as the first argument of the [curses.wrapper()](https://docs.python.org/3/library/curses.html#curses.wrapper) function.

**Return**
- ReturnMessage  
    This is a class of returned a message.
    This class has two attributes: `message (str)` and `error (bool)`.  
    `ReturnMessage.message` is the message shown in the terminal when the item is selected.
    `ReturnMessage.error` is the flag that is an error message or not.
    If `ReturnMessage.error` is True, this is treated and shown as an error message.


### get_contents

This function returns the contents at the given path in that file.
This function returns two lists of strings.
The first one is the list of directories.
The second one is the list of files.
In this context, the "directory" means an item that contains other items,
and the "file" means otherwise.

**Parameters**
- cpath: pathlib.PurePath  

**Return**
- list of directories, list of files.  


# 2. Run installer

To install the lib-file `LIBFILE` at a suitable directory, you can run `aftviewer-libinstaller LIBFILE [ext1 ext2 ...]`.
This command firstly tests if the lib-file contains the required functions (`main`, `add_args`).
This command also checks the existence of the `show_help` function and the number of arguments of these functions.
If the above test passes, this command copies the lib-file and updates a (hidden) configuration file.
The optional arguments `ext1`, `ext2`, ... are the file extensions (without dot) that will be associated with this file type.
