Videomass is hosted on [Python Package Index (PyPi)](https://pypi.org) and has the wheels for all Operative Systems that support Python and wxPython. This means that you can quickly and easily installing the binary with the Pip tool independently of the used operating system. Unfortunately I have not yet found a pythonic and cross-platform way to automate a dependency like wxPython. So, wxPython should be installed manually. 

### Essentials dependencies: 

- Python  
- wxPython

From version 1.4.1 Videomass work with both the Python2 and Python3 via a different code adaptation. 

### How to install wxPython

[wxPython Downloads](https://wxpython.org/pages/downloads/)   
[Installing wxPython-Phoenix using pip](https://wiki.wxpython.org/How%20to%20install%20wxPython)

On Windows with wxPython 4 installation you should probably also install **vc_redist.x64.exe** or **vc_redist.x86.exe** (Visual Studio) compatible with your architecture, downloadable from [Microsoft's website](https://www.microsoft.com/en-us/download/details.aspx?id=48145). Otherwise the wxPython module on Windows 
may not be loaded.
   
**Note** that this problem may have been resolved with recent versions of wxPython4.  


### Optional dependencies:
- FFmpeg >= 3.1.5 (with ffprobe and ffplay supporting)   

Videomass run even without FFmpeg installed, but it would be completely useless, of course.  

### The Pip tool

Check to see if the Pip tool is implemented with Python   

<https://www.makeuseof.com/tag/install-pip-for-python/>.

### Install

`pip install -U videomass` 

### Uninstall

`pip uninstall videomass`

-----------------
### Recommendations

If you are a user who has multiple versions of Python and wxPython installed, it is strongly discouraged to install both distributions simultaneously. If you want to try Videomass for another version of Python, remember that you can install one at a time but only after uninstalling the previous one.

Otherwise, if you need to start Videomass for multiple versions of Python, consider using the downloadable sources directly from this site. 