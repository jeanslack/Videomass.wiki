Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org) and has the wheels for all Operative Systems that support Python. This means that you can quickly and easily installing Videomass with the [pip](https://pypi.org/project/pip/) tool independently of the used operating system.   

When using the [pip](https://pypi.org/project/pip/) tool on MS Windows and MacOS to install Videomass, the [wxPython4](https://pypi.org/project/wxPython/4.0.6/) and the the [PyPubSub](https://pypi.org/project/PyPubSub/) modules will be installed automatically if not yet installed. On other OS as Gnu/Linux and FreeBsd only PyPubSub module will be installed not wxPython, the reason can be found [here](https://wxpython.org/pages/downloads/).   
***
Before proceeding go to the [Dependencies](https://github.com/jeanslack/Videomass/wiki/Dependencies) page, as not all dependencies will be installed automatically with the pip tool.
***  

Once you have the pip tool installed you can use it to install Videomass.

`pip install -U videomass` 

Or uninstall it

`pip uninstall videomass`

***

### Note for Windows users  

On Windows with wxPython4 installation you should probably also install **vc_redist.x64.exe** or **vc_redist.x86.exe** (Visual Studio) compatible with your architecture, downloadable from [Microsoft's website](https://www.microsoft.com/en-us/download/details.aspx?id=48145). Otherwise the wxPython module on Windows may not be loaded. Perhaps this problem may have been solved with the most updated versions. 
    
***

