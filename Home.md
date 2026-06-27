**Welcome to the AFTViewer wiki!**

# Introduction

Any File Type Viewer (AFTViewer) is a CUI/TUI tool made by Python to view any kind of packaged, archived, or binary files.

# Usage

```bash
usage: aftviewer [-h] [--version] [-t TYPE]
                 [- {help,version,update,libinstall,config_list,shell_completion}]
                 file

displays the contents of a file.
Supported file types ... pickle, tar, zip, jupyter.

positional arguments:
  file                  input file

options:
  -h, --help            show this help message and exit
  --version, -V         show program's version number and exit
  -t, --type TYPE       specify the file type. See above for available file
                        types. "aftviewer - help -t TYPE" will show the
                        detailed help
  - {help,version,update,libinstall,config_list,shell_completion}
                        run subcommand and exit

AFTViewer has some optional subcommands;
 - aftviewer - help -t TYPE
       shows detailed help and available options for the TYPE.
 - aftviewer - update
       runs the update of this software.
 - aftviewer - update -t TYPE
       install/update the packages required in the TYPE.
 - aftviewer - libinstall URL
       install/update additional viewers/image viewers.
 - aftviewer - config_list [-t TYPE]
       shows the current optional configuration.
       If TYPE is specified, shows the configuration for the TYPE.
 - aftviewer - version
       shows detailed version information.
 - aftviewer - shell_completion --bash >> ~/.bashrc
   aftviewer - shell_completion --zsh >> ~/.zshrc
        sets the completion script for bash/zsh.

```


# Requirements

The basic process of this software is designed to work with standard libraries of recent [Python3](https://www.python.org/).  
[Pygments](https://pygments.org/) is an optional requirement for `Jupyter`.

To show images, imaging-related libraries ([PIL (Pillow)](https://pillow.readthedocs.io/)
by default)
or shell commands (e.g., "open" in macOS) with supporting bitmap (.bmp) files are required.

# Installation

`pip` command is available.

```bash
python -m pip install git+https://github.com/MeF0504/aftviewer
```
or in Windows OS,
```bash
py -m pip install git+https://github.com/MeF0504/aftviewer
```

# Add viewers and image viewers
You can install additional viewers and image viewers by following;
```
aftviewer - libinstall URL
```
See https://github.com/topics/aftviewer for available viewers.

