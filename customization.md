
# Introduction

This page explain how to customize the PyViewer command.

## setting.json

You can change some default values by creating `setting.json` file.
If PyViewer find `$XDG_CONFIG_HOME` variable, the path is
`$XDG_CONFIG_HOME/pyviewer/setting.json`.
Otherwise the path is
`~/.config/pyviewer/setting.json`.

Sample: [sample.json](https://github.com/MeF0504/pyviewer/blob/main/samples/sample.json)  
Default values: [default.json](https://github.com/MeF0504/pyviewer/blob/main/pyviewerlib/core/default.json)

# parameters

This json file should contain one dictionary.
The available keys are following.

### "type"
**type: dictionary**  
A dictionary to define the additional supporting types and their extension of files.
A module name of an additional type is the key name of the dictionary, and the value is the string of extensions with separated by space.
e.g. "png_sample": "png jpeg jpg".  
Note that you need to put the additional module in the `pyviewerlib` directory.
See the [[Extension page|Extension]] for detail.

### "image_viewer"
**type: string/null**  
The name of the method to show images.
The treatment of this option is the same as the command-line argument (-iv).
If "PIL", "matplotlib", or "cv2" are set, use
[PIL.Image.show()](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.show),
[matplotlib.pyplot.imshow()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.imshow.html),
or [cv2.imshow()](https://docs.opencv.org/) respectively.
If another string is given, it is treated as a shell command.
The detailed behavior of this shell command can be set by the "iv_exec_cmd" option.
If null is set, search the possible modules from "PIL", "matplotlib", and "cv2".
If the image viewer is specified in both the json file and a command-line argument, the command-line argument is applied.

### "image_viewer_cui"
**type: string/null**  
This is the same as "image_viewer", but used when opening a file with CUI mode.
If both "image_viewer" and "image_viewer_cui" are set, the value of "image_viewer_cui" is used in CUI mode and that of "image_viewer" is used in other cases.
If this option is not set and "image_viewer" is set, the value of "image_viewer" is used in CUI mode and other cases.
This option is useful when a shell command is set in "image_viewer" since a shell command is not supported in CUI mode.

### "iv_exec_cmd"
**type: list of string**  
Arguments used when the shell command is specified as the image viewer.
Some special keywords are available; "%c" and "%s".
"%c" is replaced by the command (image viewer).
"%s" is replaced by the file path of the image.
These arguments are passed to the [subprocess.run()](https://docs.python.org//3/library/subprocess.html#subprocess.run) function after replacement.
Note that the file path does not necessarily match the file path given in the command line.
In some types, an image file is extracted in a temporary directory.

### "system_cmd"
**type: dictionary**  
A setting to control the behavior when opening a file in interactive_cui mode.
In interactive_cui mode, you can open a file with the system (shell) command through the [subprocess.run()](https://docs.python.org//3/library/subprocess.html#subprocess.run) function by shift+↓ key.
This setting can specify the command and arguments of that.
- "cmd"  
    **type: string/null**  
A command called when opening a file with a system command.
If set to null, "start", "open" or "xdg-open" is set in Windows OS, macOS, and Linux OS respectively.
- "args"  
    **type: list of string**  
Arguments used when opening a file with system command in interactive_cui mode.
"%c" and "%s" are replaced like "iv_exec_cmd" case.

### "pickle_encoding"
**type: string**  
The encoding used to load the pickle file.
If you mainly use pickle files made by Python2 script, please set "latin1".
This option is overwritten by the '--encoding' command-line option.

### "add_args"
**type: string/null**  
A module name to append additional command-line arguments.
Note that you need to put this module in the `pyviewerlib` directory.
See the [[Extension page|Extension]] for detail.

### "numpy_format"
**type: dictionary**  
A dictionary to specify the NumPy print format.
This dictionary is passed through to the numpy.set_printoptions() directly as a keyword argument.
Please see the [NumPy document](https://numpy.org/doc/stable/reference/generated/numpy.set_printoptions.html) for available options.

### "color_config"
**type: dictionary**  
An option to set colors used in PyViewer (excepting interactive_cui mode).
Each color type takes two values; the first one is the foreground color and the second one is the background color.
You can use these colors;  
{'k': Black, 'r': Red, 'g': green, 'y', Yellow,
'b': blue, 'c': Cyan, 'm': Magenta, 'w': White,
0-255: terminal 256 colors (if supported)}  
Configurable color types are the following.
- "error"  
    **type: [int/character/null, int/character/null]**  
Color of error messages.
- "update_message"  
    **type: [int/character/null, int/character/null]**  
color of messages shown when `pyviewer update` is executed.
- "interactive_path"  
    **type: [int/character/null, int/character/null]**  
color of "current path:" text in the interactive mode.
- "interactive_contents"  
    **type: [int/character/null, int/character/null]**  
color of "contents in this dict:" text in the interactive mode.
- "interactive_output"  
    **type: [int/character/null, int/character/null]**  
color of "output::" text in the interactive mode.
- "key_name"  
    **type: [int/character/null, int/character/null]**  
color used to show key names.
- "jupyter_input"  
    **type: [int/character/null, int/character/null]**  
color to highlight input index in jupyter file.
- "jupyter_output"  
    **type: [int/character/null, int/character/null]**  
color to highlight output index in jupyter file.
- "jupyter_type"  
    **type: [int/character/null, int/character/null]**  
color to highlight cell type in jupyter file.
- "hdf5_type"  
    **type: [int/character/null, int/character/null]**  
color to highlight attributes of data in hdf5 file.

### "cui_color_config"
**type: dictionary**  
An option to set colors in interactive_cui mode.
Each color type takes two values, which is the same as the "color_config" option.
Configurable color types are following.
- "top"  
    **type: [int/character/null, int/character/null]**  
Color of the top window.
- "left"  
    **type: [int/character/null, int/character/null]**  
Color of the left side bar.
- "error"  
    **type: [int/character/null, int/character/null]**  
Color of error messages.
- "file_info"  
    **type: [int/character/null, int/character/null]**  
Color of file information (line number etc.)
- "dir_index"  
    **type: [int/character/null, int/character/null]**  
Color of index number of directories in side bar.
- "file_index"  
    **type: [int/character/null, int/character/null]**  
Color of index number of files in side bar.
