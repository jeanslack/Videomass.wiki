Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the [wheels](https://packaging.python.org/specifications/binary-distribution-format/) for all supported operating systems on which [Python](https://www.python.org/) is installed and which can support the [wxPython](https://www.wxpython.org/) Phoenix toolkit. This means you can open a console (command prompt for Windows or terminal for Unix) and install, update or remove Videomass:  

### Installation
`python3 -m pip install videomass` 

> **MS-Windows** and **MacOS** all dependency packages will be auto-installed.   
>
> **Gnu/Linux** and **FreeBSD** require manual installation of [wxPython](https://www.wxpython.org/) (the reason can be found [here](https://wxpython.org/pages/downloads/)) using your official package manager or using pip to install a [specific version of wxPython](https://extras.wxpython.org/wxPython4/extras/linux/) compatible with your Linux distribution.   
 
### Update
`python3 -m pip install -U videomass`
  
### Run Videomass from command line

`videomass [-h] [-v] [-c]`   


### Run Videomass from Python
      
```Python
$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from videomass import gui_app
>>> gui_app.main()
``` 

### Uninstall
`python3 -m pip uninstall videomass`  
    
***