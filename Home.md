**Welcome to the AFTViewer wiki!**

# Introduction

Any File Type Viewer (AFTViewer) is a CUI/TUI tool made by Python to view any kind of packaged, archived, or binary files.

# Usage

```bash
usage: aftviewer [-h] [--version] [-t TYPE]
                 [- {help,update,config_list,shell_completion}]
                 file

displays the contents of a file.
Supported file types ... hdf5, pickle, numpy, np_pickle, tar, zip, sqlite3,
raw_image, jupyter, e-mail, xpm, stl, fits, healpix, excel, root, plist.

positional arguments:
  file                  input file

options:
  -h, --help            show this help message and exit
  --version, -V         show program's version number and exit
  -t, --type TYPE       specify the file type. See above for available file
                        types. "aftviewer - help -t TYPE" will show the
                        detailed help
  - {help,update,config_list,shell_completion}
                        run subcommand and exit

AFTViewer has some optional subcommands;
 - aftviewer - help -t TYPE
       shows detailed help and available options for the TYPE.
 - aftviewer - update
       runs the update of AFTViewer.
 - aftviewer - update -t TYPE
       install/update the packages required in the TYPE.
 - aftviewer - config_list [-t TYPE]
       shows the current optional configuration.
       If TYPE is specified, shows the configuration for the TYPE.
 - aftviewer - shell_completion --bash >> ~/.bashrc
   aftviewer - shell_completion --zsh >> ~/.zshrc
        sets the completion script for bash/zsh.

```


# Requirements

The basic process of this software is designed to work with standard libraries of recent [Python3](https://www.python.org/).  
To show some kinds of files, external libraries are required.

e.g.)
- [numpy](https://numpy.org/) for numpy, xpm, np_pickle
- [h5py](https://docs.h5py.org/) for hdf5
- [rawpy](https://letmaik.github.io/rawpy/api/rawpy.RawPy.html) for raw_image
- [numpy-stl](https://pypi.org/project/numpy-stl/) for stl.

The following libraries are not always necessary but are useful if available.
- [numpy](https://numpy.org/) for hdf5
- [tabulate](https://pypi.org/project/tabulate/) for sqlite3
- [Matplotlib](https://matplotlib.org/) or [Plotly](https://plotly.com/python/) for stl to display 3-D model.

To show images, imaging-related libraries
(Currently supporting libraries are
[PIL (Pillow)](https://pillow.readthedocs.io/),
[Matplotlib](https://matplotlib.org/),
[OpenCV](https://pypi.org/project/opencv-python/),
or [bokeh](https://bokeh.org/))
or shell commands (e.g. "open" in macOS) with supporting bitmap (.bmp) files are required.

# Installation

`pip` command is available.

```bash
python -m pip install git+https://github.com/MeF0504/aftviewer
```
or in Windows OS,
```bash
py -m pip install git+https://github.com/MeF0504/aftviewer
```

If you want to install all modules used in AFTViewer,
```bash
python -m pip install "aftviewer[all] @ git+https://github.com/MeF0504/aftviewer"
# or
py -m pip install "aftviewer[all] @ git+https://github.com/MeF0504/aftviewer"
```

