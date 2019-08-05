Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org) and has the wheels for all Operative Systems that support Python. This means that you can quickly and easily installing Videomass with the pip tool independently of the used operating system.   

On Windows and MacOs, when you use the pip tool with Python3 to install Videomass, wxPython Phoenix and the PyPubSub module will also be installed automatically if not yet installed. When instead you use the pip tool with Python2 to install Videomass the dependencies could not be installed automatically since the version of wxPython for Python2 is not available on PyPi.   

Unfortunately I haven't found a python way to automate a dependency like wxPython on any Linux distribution, so you'll have to use your [package manager](https://en.wikipedia.org/wiki/Package_manager).   

Finally, the dependencies are not always satisfied and so wxPython, Pip and FFmpeg should be installed manually. 

***

### Essentials dependencies: 

- [Python >=3.7](https://www.python.org/)  
- [wxPython Phoenix (new release)](https://wxpython.org/)
- [pip](https://pypi.org/project/pip/)
- [ffmpeg](https://ffmpeg.org/)

Or (if you still use Python2)

- [Python >=2.7](https://www.python.org/)  
- [wxPython Classic (old release)](https://sourceforge.net/projects/wxpython/files/wxPython/)
- [pip](https://pypi.org/project/pip/)
- [ffmpeg](https://ffmpeg.org/)

***

### Python, which version?

You probably already have a newer version of Python installed on your system. Although Videomass 
supports Python2 and Python3, I recommend using Python3, since Python2 will terminate support by 
January 1, 2020 and then become obsolete.

***

### The Pip tool

If you have a recent version of Python, you probably already have the pip tool. 
Otherwise you will need to install it separately.   
In the following link you will find useful explanations for each operating system:   

<https://www.makeuseof.com/tag/install-pip-for-python/>.

Once you have the pip tool installed you can use it to install Videomass.

`pip install -U videomass` 

Or uninstall it

`pip uninstall videomass`

***

### How to install wxPython

If you have installed Videomass with the pip tool but wxPython has not been installed automatically it means that: 

**1)** You are a Linux user.   

Then you can try searching for it with your [package manager](https://en.wikipedia.org/wiki/Package_manager) using the following search terms:   

- `python-wxgtk` for old wxPython Classic    
- `python3-wxgtk` for new wxPython Phoenix.  

Otherwise you can search if a more updated release of wxPython Phoenix is available and compatible with your Linux distribution and install it with the pip tool:   
[https://wxpython.org/pages/downloads/](https://wxpython.org/pages/downloads/)   
[https://wiki.wxpython.org/How%20to%20install%20wxPython](https://wiki.wxpython.org/How%20to%20install%20wxPython)

**2)** You are a MacOs/Windows user with Python2.7 installed.   

If you don't want to switch to Python3, then you should install the [old release](https://sourceforge.net/projects/wxpython/files/wxPython/) of the wxPython, which is not on [PyPi](https://pypi.org) and pip cannot install it as a dependency.         

***

### Note for Windows users  

On Windows with wxPython Phoenix installation you should probably also install **vc_redist.x64.exe** or **vc_redist.x86.exe** (Visual Studio) compatible with your architecture, downloadable from [Microsoft's website](https://www.microsoft.com/en-us/download/details.aspx?id=48145). Otherwise the wxPython module on Windows may not be loaded. Perhaps this problem may have been solved with the most updated versions. 
    
***

### FFmpeg, where do I find it?:  

Videomass run even without FFmpeg installed, but it would be completely useless, of course.   

- On Linux you can find it and install it with the [package manager](https://en.wikipedia.org/wiki/Package_manager).

- On MacOsX you can install it with a third-party manager, for example [homebrew](https://brew.sh/).

- On Windows you will need to [download](https://ffmpeg.org/download.html) and install it manually

 
***

### Recommendations

If you are a user who has multiple versions of Python and wxPython installed, it is strongly discouraged to install both distributions of the Videomass simultaneously. If you want to try Videomass for another version of Python, remember that you can install one at a time but only after uninstalling the previous one.

Otherwise, if you need to start Videomass for multiple versions of Python, consider using the downloadable sources directly from this site. 

