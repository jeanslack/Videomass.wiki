Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the [wheels](https://packaging.python.org/specifications/binary-distribution-format/) for all supported operating systems that have [Python](https://www.python.org/) installed and which can be them supported by the [wxPython](https://www.wxpython.org/) Phoenix toolkit. This means you can open a console (command prompt for Windows or terminal for Unix) and install, update or remove Videomass simply by typing the following commands:  

### Installing Videomass
`python3 -m pip install videomass` 

> <ins>**MS-Windows and Mac-OS:**</ins> when you install Videomass using [pip](https://pypi.org/project/pip/), all dependency packages will be auto-installed.   
>
> <ins>**Gnu/Linux and FreeBSD:**</ins> only [PyPubSub](https://pypi.org/project/PyPubSub/), [youtube_dl](https://pypi.org/project/youtube_dl/) and [requests](https://pypi.org/project/requests/) packages will be installed, not wxPython (the reason can be found [here](https://wxpython.org/pages/downloads/)).  
So, you should install wxPython-Phoenix manually using your official package manager or using pip to install a [specific version of wxPython](https://extras.wxpython.org/wxPython4/extras/linux/) compatible with your system.  

### Updating Videomass, youtube-dl and yt-dlp
`python3 -m pip install -U videomass youtube_dl yt_dlp`
  
### Run Videomass

By typing the following command: `videomass`  
 
> <ins>**Gnu/Linux and FreeBSD:**</ins> a launcher should be even created in the application 
launcher of your desktop environment.   
>
> <ins>**MS-Windows and Mac-OS:**</ins> opening a console and just typing `videomass` command.  

Videomass can also be run in interactive mode with the Python interpreter too:      
```Python
$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from videomass import gui_app
>>> gui_app.main()
``` 

### Uninstall Videomass
`python3 -m pip uninstall videomass`  
    
***