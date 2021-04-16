Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the wheels for all Operative Systems that support Python, this means that you can quickly and easily installing Videomass with the [pip](https://pypi.org/project/pip/) command independently of the used operating system.    
The following commands assume you have [Python3](https://www.python.org/) and [pip3](https://pypi.org/project/pip/) already installed, otherwise you could visit the [Installing and Dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-and-Dependencies) wiki page.   

### Install or update Videomass
`python3 -m pip install -U videomass` 

> <ins>**MS-Windows and Mac-OS:**</ins> when you install Videomass using [pip](https://pypi.org/project/pip/), all dependency packages will be auto-installed.   
>
> <ins>**Gnu/Linux and FreeBSD:**</ins> only [PyPubSub](https://pypi.org/project/PyPubSub/), [youtube_dl](https://pypi.org/project/youtube_dl/) and [requests](https://pypi.org/project/requests/) packages will be installed, not wxPython (the reason can be found [here](https://wxpython.org/pages/downloads/)).  
So, you should install wxPython-Phoenix manually using your official package manager or using pip to install a [specific version of wxPython](https://extras.wxpython.org/wxPython4/extras/linux/) compatible with your system.  
  
### Run Videomass

On your operating system console, type the following command: `videomass`  
 
> <ins>**Note:**</ins>
> - On Linux and FreeBSD a launcher should be even created in the application 
launcher of your desktop environment.   
> - On Mac-Os and MS-Windows open a console and just type 
`videomass` command to start Videomass.  

Videomass can also be run in interactive mode with the Python interpreter too:      
```Python
$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from videomass3 import Videomass3
>>> Videomass3.main()
``` 

### Uninstall Videomass
`python3 -m pip uninstall videomass`  
    
***