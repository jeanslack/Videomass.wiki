Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the wheels for all Operative Systems that support Python. This means that you can quickly and easily installing Videomass with the [pip](https://pypi.org/project/pip/) tool independently of the used operating system.   

When using the [pip](https://pypi.org/project/pip/) tool to install Videomass on MS-Windows and MacOS, the [wxPython4](https://pypi.org/project/wxPython/4.0.6/), [PyPubSub](https://pypi.org/project/PyPubSub/) and [youtube_dl](https://pypi.org/project/youtube_dl/) packages will be installed automatically if not yet installed. On Gnu/Linux and FreeBsd only PyPubSub and youtube-dl modules will be installed not wxPython (the reason can be found [here](https://wxpython.org/pages/downloads/)), so you should install wxPython4 manually.   
***
Before proceeding go to the [Dependencies](https://github.com/jeanslack/Videomass/wiki/Dependencies) page, as not all dependencies will be installed automatically with the pip tool.
***  

Once you have the pip tool installed you can use it to install Videomass.

`python3 -m pip install -U videomass` 

Or uninstall it

`python3 -m pip uninstall videomass`
    
***

