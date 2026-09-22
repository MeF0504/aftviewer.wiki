# Introduction

This page explain how to customize the appearance/behavior of the AFTViewer command.

## setting.json

You can change some setting values by creating `setting.json` file in the configuration directory.
If AFTViewer find `$XDG_CONFIG_HOME` variable, the configuration directory is
`$XDG_CONFIG_HOME/aftviewer`.
Otherwise the directory is `~/.config/aftviewer`.

Sample: [sample.json](https://github.com/MeF0504/aftviewer/blob/main/samples/setting_sample.json)  
Default values: [default.json](https://github.com/MeF0504/aftviewer/blob/main/aftviewer/core/default.json)

# parameters

This json file should be consist of one dictionary.
The keys could be specified in this dictionary are "config", and "colors".  
The details are following.

## "config"
**type: dictionary**  
This dictionary define default values of configuration parameters.
Possible keys in this dictionary are "defaults" or file-type names.
The "defaults" set the values used by multiple file types if the parameter is not set on each file type.
Keys of file types set the values only used in this file type.
In the case that the key is file type, values of both parameters in "defaults" and file-type-specific parameters are able to set.
The parameters that can be set are as follows.

### "defaults"

- **"image_viewer"**  
**type: string**  
*default: ""*  
The name of the method to show images.
This option sets the default value of the image viewer.
In default, "None" and "PIL" are available.
If "None" is set, image no library is called and image is not shown.
If "PIL" is set,
[PIL.Image.show()](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.show) is used to show an image.
Key names in "iv_cmds" are also settable.
See the "iv_cmds" section below for more details.
If set to empty, search the possible modules from "PIL", "matplotlib", "cv2", and "bokeh".
If the image viewer is specified in both the json file and a command-line argument, the command-line argument is applied.

- **"image_viewer_cui"**  
**type: string**  
*default: ""*  
This is the same as "image_viewer", but used when opening a file with CUI mode.
If both "image_viewer" and "image_viewer_cui" are set, the value of "image_viewer_cui" is used in CUI mode, and that of "image_viewer" is used in other cases.
If this option is not set and "image_viewer" is set, the value of "image_viewer" is used in CUI mode and other cases.
Note that image viewers in "iv_cmds" are not available in CUI mode.
Thus, this option is useful when a shell command is set in "image_viewer".

- **"iv_cmds"**  
**type: dictionary**  
*default: {}*  
A dictionary consisting of {"name": ["command", "option", "%s"]}.
The key is used as the shortcut name to specify the image viewer. Also see the "image_viewer" section.
The value is the command list to show an image.
Note that the first component is assumed to be a command and checks its existence and executable.
"%s" is replaced with the path of the image file.


- **"image_width"**  
**type: integer**  
*default: 0*  
Set the shown width of the image. If the set value < 1, use the image width itself.
The implementation depends on each image viewer.

- **"system_cmd"**  
**type: string**  
*default: ""*  
A command called when opening a file with a system command.
In interactive_cui mode, you can open a file with the system (shell) command through the [subprocess.run()](https://docs.python.org//3/library/subprocess.html#subprocess.run) function by shift+↓ key.
If set to empty, "start", "open" or "xdg-open" is set in Windows OS, macOS, and Linux OS respectively.

- **"system_cmd_args"**  
**type: list of string**  
*default: ["%c", "%s"]*  
Arguments used when opening a file with system command in interactive_cui mode.
"%c" and "%s" are replaced as follows,
"%c" is replaced by "system_cmd" and "%s" is replaced by the file path to open.

- **"timezone"**  
**type: string**  
*default: ""*  
Timezone of the current system.
If set to empty, use the system default timezone.
Available timezone names are based on [zoneinfo](https://docs.python.org/ja/3/library/zoneinfo.html).


- **"date_format"**  
**type: string**  
*default: "%x-%X (%Z)"*  
String format to show the datetime objects.
See https://docs.python.org/ja/3/library/datetime.html#format-codes for more information.


- **"pp_kwargs"**  
**type: dictionary**  
*default: {"compact": true}*  
A dictionary passed to the `pprint.pprint()` or `pprint.pformat()` functions as a keyword arguments.
Please see [Python document](https://docs.python.org/3/library/pprint.html#pprint.PrettyPrinter) for available options.

- **"numpy_printoptions"**  
**type: dictionary**  
*default: {"threshold": 300}*  
A dictionary to specify the NumPy print format.
This dictionary is passed through to the `numpy.set_printoptions()` directly as a keyword argument.
Please see the [NumPy document](https://numpy.org/doc/stable/reference/generated/numpy.set_printoptions.html) for available options.

- **"cui_linenumber"**  
**type: bool**  
*default: false*  
If true, show the line number in the main window of CUI mode.

- **"cui_wrap"**  
**type: bool**  
*default: false*  
If true, texts in the main window of CUI mode are wrapped to display.

### "pickle"

- **"encoding"**  
**type: string**  
*default: "ASCII"*  
The encoding used to load the pickle file.
If you mainly use pickle files made by Python2 script, please set "latin1".
This option is overwritten by the '--encoding' command-line option.

### "jupyter"

- **"show_number"**  
**type: bool**  
*default: false*  
 If true, show `(current index)/(number of cells)` at the cell number line.

- **"encoding"**  
**type: string**  
*default: "utf-8"*  
The encoding used to load the Jupyter file.

- **"syntax_highlight"**  
**type: bool**  
*default: true*  
If true and 'pygments' is installed, syntax highlight is applied to the code cells in Jupyter file.

- **"language"**  
**type: string**  
*default: ""*  
default language for pygments syntax highlight.
If set to empty, try to set language from meta data of notebook.
See https://pygments.org/languages/ for available languages.

- **"highlight_style"**  
**type: string**  
*default: "default"*  
The style of syntax highlight. See [Pygments styles](https://pygments.org/styles/) for available styles.


## "colors"
**type: dictionary**  
This dictionary defines color settings.
Each color type takes two values; the first one is the foreground color and
the second one is the background color.
Available values are following:  
'k' (Black), 'r' (Red), 'g' (Green), 'y' (Yellow),
'b' (Blue), 'c' (Cyan), 'm' (Magenta), 'w' (White),
0-255 (terminal 256 colors if supported),
or '' (not set)  
Keys of this dictionary is same as "config" dictionary: "defaults" or file-type names.
Parametes and values in each key also works as the same.
The parameters that can be set are as follows.

### defaults

- **"msg_error"**  
*default: ["r", ""]*  
Color of error messages.

- **"msg_warn"**  
*default: ["y", ""]*  
Color of warning messages.

- **"msg_key_name"**  
*default: ["k", "y"]*  
color used to show key names.

- **"interactive_path"**  
*default: ["", "c"]*  
color of "current path:" text in the interactive mode.

- **"interactive_contents"**  
*default: ["", "g"]*  
color of "contents in this dict:" text in the interactive mode.

- **"interactive_output"**  
*default: ["", "r"]*  
color of "output::" text in the interactive mode.

- **"cui_main"**  
*default: ["w", "k"]*  
Color of the main window of the CUI mode.

- **"cui_top"**  
*default: ["w", "g"]*  
Color of the top window of the CUI mode.

- **"cui_left"**  
*default: ["w", "b"]*  
Color of the left side bar of the CUI mode.

- **"cui_error"**  
*default: ["r", "k"]*  
Color of error messages of the CUI mode.

- **"cui_search"**  
*default: ["w", "m"]*  
Color to highlight found word in the CUI mode.

- **"cui_file_info"**  
*default: ["y", "k"]*  
Color of file information (line number etc.) of the CUI mode.

- **"cui_dir_index"**  
*default: ["g", "w"]*  
Color of index number of directories in side bar of the CUI mode.

- **"cui_file_index"**  
*default: ["m", "w"]*  
Color of index number of files in side bar of the CUI mode.

### "jupyter"

- **"input_color"**  
*default: ["c", ""]*  
Color to highlight input index in jupyter file.

- **"output_color"**  
*default: ["r", ""]*  
Color to highlight output index in jupyter file.

- **"type_color"**  
*default: ["g", ""]*  
Color to highlight cell type in jupyter file.

