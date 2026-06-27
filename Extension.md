
# Introduction
You can append a new supporting file type of AFTViewer on your own.

To Do that,
1. Create a new git repository including new viewers.
1. run `aftviewer - libinstall URL`.

The details are in the following.

# 1. Create a new git repository
Note: See [here](https://github.com/MeF0504/aftviewer-viewer-util) for an example.
Create a git repository with the following structure;
``` text
repo
|- config.toml
|- requirements.txt
|- viewers
    |- viewer1.py
    |- viewer2.py
|- image_viewers
    |- image_viewer1.py
```
`viewer1`, `viewer2` are treated as file type names of additional viewers.
Details of these files are explained at the following.

`config.toml` is the configuration file.
This file should be, e.g.
``` toml
[viewer1]
version = "1.0.0"
ext = "hoge fuga"
[viewer1.config]
para1 = 1
para2 = true

[viewer2]
version = "1.0.0"
ext = "hoge fuga"

[image_viewer1]
version = "1.0.0"
```
`version` denotes the version of each viewer, image_viewer.
`ext` is the file name extension for the viewer that will be associated with this file type.
For viewer settings, default parameters are settable at the `viewer1.config` table.

## Viewer files
Python scripts to view an additional file type.
This file should include `main` function and `add_args` function.
`show_help` function is also useful to display the file-type-specific help message.

### main function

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


### add_args function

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


### show_help function

This function shows the file type specific help message.
`help_template` function in [[API reference page|API-reference]] provides a help template.

**Parameters**
- None

**Return**
- None

### Interactive mode

I append some explanation to use `--interactive` and/or `--interactive_cui` mode.
To use these modes, you need to define additional functions, called `show_func` and `get_contents`.
These functions are passed as arguments of `interactive_view` and/or `interactive_cui` functions.
See [[API reference|API-reference]] for details.

#### show_func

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


#### get_contents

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

## Image viewer files
Python scripts to view an image file.
This file should include `show_image_file` function and `show_image_ndarray` function.

### show_image_file

This function shows the image file at the given path.

**Parameters**
- img_file: str  
    The path to the image file.

**Return**
- bool  
    Return True if the image is shown correctly.

### show_image_ndarray

This function shows the image file at the given path.

**Parameters**
- data: numpy.ndarray  
    Data array of the image. Basically the type of this data is [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html).
    The shape of this data is [h, w, 3] : RGB or [h, w, 4] : RGBA. (here, `h` is the height and `w` is the width of the image data.)

**Return**
- bool  
    Return True if the image is shown correctly.


# 2. Run installer

To install the repository as additional viewer, run `aftviewer - libinstall URL`.
Here, `URL` is the URL to clone the repository.
To update the additional viewers, please run the same command.
