Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org) and has the wheels for all Operative Systems that support Python. This means that you can quickly and easily installing Videomass with the [pip](https://pypi.org/project/pip/) tool independently of the used operating system.   

When using the [pip](https://pypi.org/project/pip/) tool on MS Windows and MacOS to install Videomass, if wxPython is not installed the [wxPython4](https://pypi.org/project/wxPython/4.0.6/) and the the [PyPubSub](https://pypi.org/project/PyPubSub/) modules will be installed automatically if not yet installed. On other OS as Gnu/Linux and FreeBsd only PyPubSub module will be installed not wxPython, the reason can be found [here](https://wxpython.org/pages/downloads/).   
 
***

### Essentials dependencies: 

- [Python >=3.7](https://www.python.org/)  
- [wxPython4](https://wxpython.org/)
- [pip](https://pypi.org/project/pip/)
- [ffmpeg](https://ffmpeg.org/)  

Once you have the pip tool installed you can use it to install Videomass.

`pip install -U videomass` 

Or uninstall it

`pip uninstall videomass`

***

If you have installed Videomass with the pip tool but wxPython has not been installed automatically it means that you are not a Windows/MacOS user. Then you can try searching for it with your [package manager](https://en.wikipedia.org/wiki/Package_manager) using the following search terms:   

`python3-wxgtk` 

Otherwise you can search if a more updated release of wxPython Phoenix is available and compatible with your Linux distribution and install it with the pip tool:   
[https://wxpython.org/pages/downloads/](https://wxpython.org/pages/downloads/)   
[https://wiki.wxpython.org/How%20to%20install%20wxPython](https://wiki.wxpython.org/How%20to%20install%20wxPython)         

***

### Note for Windows users  

On Windows with wxPython4 installation you should probably also install **vc_redist.x64.exe** or **vc_redist.x86.exe** (Visual Studio) compatible with your architecture, downloadable from [Microsoft's website](https://www.microsoft.com/en-us/download/details.aspx?id=48145). Otherwise the wxPython module on Windows may not be loaded. Perhaps this problem may have been solved with the most updated versions. 
    
***

### FFmpeg, where do I find it?:  

Videomass run even without FFmpeg installed, but it would be completely useless, of course.   

- On Linux you can find it and install it with the [package manager](https://en.wikipedia.org/wiki/Package_manager).

- On MacOsX you can install it with a third-party manager, for example [homebrew](https://brew.sh/) or download the statically compiled binaries from  http://www.evermeet.cx/ffmpeg/.

- On Windows you will need to download and install it manually or use the statically compiled binaries from https://ffmpeg.zeranoe.com/builds/ and use them locally

