
# Introduction
This page explain the API references to extend the AFTViewer.
Also see [[Extension page|Extension]].

# Variables
## GLOBAL_CONF
```python

Global configuration variable.
This variable contains following attributes.

Attributes:
debug: bool
    Debug mode is enabled or not.
conf_dir: pathlib.Path
    Configuration directory.
    default: "$XDG_CONFIG_HOME/aftviewer" or "~/.config/aftviewer"
types: MappingProxyType[str]
    Supported file types and its extensions.
logname: str
    Log name used in logger.
pack_list: tuple[str, ...]
    List of package names that are installed.
add_viewers: dict[str, list[str, str]]
    Additional viewers information (version, library path).
add_image_viewers: dict[str, list[str, str]]
    Additional image viewers information (version, library path).

```

# Types
## Args
```python

wrapper of argument parser. The following attributes are examples
that are used in some of default file types.
The actual arguments depends on the file type.
Type 'aftviewer - help -t <file type>' to see the selectable arguments.

Attributes:
file: str
    opened file.
type: str
    file type.
subcmd: str or None
    subcommand name if specified, otherwise None.
image_viewer: str
    Image viewer which specify the method to open an image file.
    If image viewer is specified at both command line and setting file
    (setting.json), command value has priority.
encoding: str
    The name of the encoding used to open the file.
verbose: bool
    Show the details if --verbose|-v is set.
key: list of keys
    Specify the keys/pathes to show the information.
interactive: bool
    Open the file with interactive mode if --interactive|-i is set.
cui: bool
    Open the file with interactive-cui mode if --interactive_cui|-c is set.
output: str
    Specify the output file.

Note that verbose, key, interactive, and interactive_cui options
are exclusive.

```

## ReturnMessage
```python

class for returned message.

Attributes:
message: str
    returned message.
error: bool
    True if this message is an error.

```

# Functions
## args_chk
```python

return True if a given attribute is set in args.
NOTE: This function supports only default attributes.

Parameters
----------
args: Args
    The arguments given by the command line.
attr: str
    The attribute to check that is set from the command line.

Returns
-------
bool
    Return True if the attribute is set correctly.

```

## get_config
```python

get the current configuration value.

Parameters
----------
key: str
    configuration key name.
filetype: str or None
    set file type name of the script calling this function
    to return proper value.
    if None, use the file type set from command arguments or
    got from the file extension.

Returns
-------
Any
    Return specified configuration value. If it is not set, return None.

```

## get_col
```python

get the color id of a given name.

Parameters
----------
name: str
    A name of the color. Please see wiki
    (https://github.com/MeF0504/aftviewer/wiki/Customization#colors)
    for details.
filetype: str or None
    set file type name of the script calling this function
    to return proper value.
    if None, use the file type set from command arguments or
    got from the file extension.

Returns
-------
str or int
    foreground color id. If the name is incorrect, return None.
str or int
    background color id. If the name is incorrect, return None.

```

## get_args
```python

Return the NameSpace of the argument specified on the command line.

Parameters
----------
None

Returns
-------
Args
    NameSpace of the argument

```

## cprint
```python

print message in color.

Parameters
----------
str1: str
    The message to be printed in color.
str2: str
    The message to be printed after str1 without color.
fg: str, int, or None
    The key of the foreground color. Possible values are
        'k': black, 'r': red, 'g': green, 'y': yellow,
        'b': blue, 'c': cyan, 'm': magenta, 'w': white,
        0-255: The color id corresponding to the 256 terminal colors.
bg: str, int, or None
    The key of the background color. Possible values are the same as fg.
**kwargs:
    Keyword arguments to be passed to the print function.

Returns
-------
None

```

## print_key
```python

print the key name with emphasis.

Parameters
----------
key_name: str
    the key name.
**kwargs
    Keyword arguments to be passed to the print function.

Returns
-------
None

```

## print_error
```python

print error message.

Parameters
----------
msg: string
    Error message.
**kwargs
    Keyword arguments to be passed to the print function.

Returns
-------
None

```

## print_warning
```python

print warning message.

Parameters
----------
msg: string
    warning message.
**kwargs
    Keyword arguments to be passed to the print function.

Returns
-------
None

```

## interactive_view
```python

provide the interactive UI to show the contents.

Parameters
----------
fname: str
    An opened file name.
get_contents: Callable[[PurePath], tuple[List[str], List[str]]]
    A function to get lists of directories and files.
    The argument is the path to an item.
    The first return value is a list of directory names,
    and the second return value is a list of file names.
    In this context, a directory means something that includes
    files and directories, and a file means something that includes data.
show_func: Callable[[str, **kwargs], ReturnMessage]
    A function to show the contents.
    The first argument is the path to a file.
    Other arguments are treated as keyword arguments.
    Please see the wiki for possible keywords.
    The return value is the ReturnMessage. It is treated as
    an error message if ReturnMessage.error is True. Otherwise, it is
    treated as a standard message.
purepath: PurePath, PurePosixPath, or PureWindowsPath
    Specify the class to treat the path-like object.
    This is because in some case, the separator shoud be '/' not '\'
    even if the OS is Windows.

Returns
-------
None

```

## run_system_cmd
```python

open the file using the system command.

Parameters
----------
fname: str
    a file name to be opened.

Returns
-------
bool
    Return True if the command succeeded, otherwise False.

```

## show_keys_dict
```python

Show the detailed information of specified keys in the dictionary.
If key is an empty list, list all the keys in the dictionary.

Parameters
----------
data: dict
    target data.
key: list[Any]
    List of keys to be shown.

Returns
-------
None

```

## get_item_dict
```python

Get the value of the specified path.

Parameters
----------
data: dict
    target data.
cpath: str
    path to the item. In this function, the dictionary is treated
    like a directory, and other values are treated like files.

Returns
-------
None

```

## get_contents_dict
```python

Get lists of directories and files for a specified path.
This function is available as the input to the interactive
and interactive_cui viewers.
See https://github.com/MeF0504/aftviewer/wiki/Extension#get_contents.

Parameters
----------
data: dict
    target data.
path: str
    path to the item.

Returns
-------
list[str], list[str]
    lists of directories and files.

```

## show_func_dict
```python

Return the detailed information of the specified path.
This function is available as the input to the interactive
and interactive_cui viewers.
See https://github.com/MeF0504/aftviewer/wiki/Extension#show_func.

Parameters
----------
data: dict
    target data.
cpath: str
    path to the item shown.

Returns
-------
ReturnMessage
    result message. This includes the detailed information message
    of the specified path and the flag of the error message.

```

## is_image
```python

judge whether the file of a given path is an image file.

Parameters
----------
path: str or PathLike
    a path to a file judging whether it is an image file or not.

Returns
-------
bool
    return True if the file is judged as an image file.

```

## show_image_file
```python

show an image file with the image viewer.

Parameters
----------
img_file: str
    image file.
args: Args
    The arguments given by the command line.
wait: bool
    If true, wait to press any key after opening the image file
    by the command.
    Default: True.

Returns
-------
True, False, or None
    Return True if the file opened successfully and
    False if opening file failed.
    If a module to open the image is not found, return None.

```

## show_image_ndarray
```python

show a given ndArray as an image with the image viewer.

Parameters
----------
data: array-like
    Data to be shown as an image. the shape of the data should be
    (h, w, 3) or (h, w, 4).
    Some image viewers requires numpy.ndarray data.
name: str
    The name of the image.
args: Args
    The arguments given by the command line.
wait: bool
    If true, wait to press any key after opening the image file
    by the command.
    Default: True

Returns
-------
bool
    Return True if the file opened successfully and
    False if opening file failed.
    If a module to open the image is not found, return None.

```

## help_template
```python

offer a template for help messages.

Parameters
----------
filetype: str
    The file type of help message. This file type is required to be
    supported by the `aftviewer` command.
description: str
    the description of the file type.
add_args: Callable or None
    A function to add optional arguments.
    This function takes one variable which type is ArgumentParser.

Returns
-------
str
    the help message.

```

## add_args_imageviewer
```python

add optional argument --image_viewer.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_encoding
```python

add optional argument --encoding.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_output
```python

add optional argument --output.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_verbose
```python

add optional argument --verbose.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_key
```python

add optional argument --key.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_interactive
```python

add optional argument --interactive.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_cui
```python

add optional argument --interactive_cui.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
kwargs:
    keyword arguments passed to parser.add_argument function.

Returns
-------
None

```

## add_args_specification
```python

add optional arguments that are used to specify items.

Parameters
----------
parser: ArgumentParser
    ArgumentParser which optional arguments will be added.
verbose: bool
    add optional argument --verbose
key: bool
    add optional argument --key
interactive: bool
    add optional argument --interactive
cui: bool
    add optional argument --interactive_cui
kwargs_v: dict
    keyword arguments passed to add_argument for verbose option.
kwargs_k: dict
    keyword arguments passed to add_argument for key option.
kwargs_i: dict
    keyword arguments passed to add_argument for interactive option.
kwargs_c: dict
    keyword arguments passed to add_argument for interactive_cui option.

Returns
-------
None

```

## interactive_cui
```python

provide the CUI (TUI) to show the contents.

Parameters
----------
fname: str
    An opened file name.
get_contents: Callable[[PurePath], tuple[list[str], list[str]]]
    A function to get lists of directories and files.
    The argument is the path to an item.
    The first return value is a list of directory names,
    and the second return value is a list of file names.
    In this context, a directory means something that includes
    files and directories, and a file means something that includes data.
show_func: Callable[[str, **kwargs], ReturnMessage]
    A function to show the contents.
    The first argument is the path to a file.
    Other arguments are treated as keyword arguments.
    Please see the wiki for possible keywords.
    The return value is the ReturnMessage. It is treated as
    an error message if ReturnMessage.error is True. Otherwise, it is
    treated as a standard message.
purepath: PurePath, PurePosixPath, or PureWindowsPath
    Specify the class to treat the path-like object.
    This is because in some case, the separator shoud be '/' not '\'
    even if the OS is Windows.

Returns
-------
None

```

