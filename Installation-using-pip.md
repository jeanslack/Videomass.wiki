*** 
### This wiki page covers Videomass installation using pip 
- **It is assumed that you have Python installed on your system.**
- **Make sure to install the [required dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-dependencies).**
- **Before proceeding, it is recommended to create a [virtual environment](https://docs.python.org/3/tutorial/venv.html).**
***

Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the [wheels](https://packaging.python.org/specifications/binary-distribution-format/) for all supported operating systems on which [Python](https://www.python.org/) is installed and which can support the [wxPython](https://www.wxpython.org/) Phoenix toolkit. This means you can open a console (command prompt for Windows or terminal for Unix) and install, update or remove Videomass:  

### Installation
`python3 -m pip install videomass` 

> **MS-Windows** and **MacOS** python dependency packages will be resolved automatically.   
>
> **Gnu/Linux** and **FreeBSD** require manual installation of [wxPython](https://www.wxpython.org/) (the reason can be found [here](https://wxpython.org/pages/downloads/)) using your official package manager or using pip to install a [specific version of wxPython](https://extras.wxpython.org/wxPython4/extras/linux/) compatible with your Linux distribution.   
 
### Update
`python3 -m pip install --upgrade videomass`
  
### Run Videomass from command line

`videomass`  

`videomass [-h] [-v] [-c] [--make-portable]` 


### Run Videomass from Python
      
```Python
>>> from videomass import gui_app
>>> gui_app.main()
``` 

### Uninstall
`python3 -m pip uninstall videomass`  
    
***