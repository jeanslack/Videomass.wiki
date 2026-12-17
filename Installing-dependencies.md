*** 
### This wiki page is intended for application development and covers:   
- **Manual installation of dependencies**
***

### Required
   
- [Python](https://www.python.org/) >= 3.11.0
- [wxPython-Phoenix](https://wxpython.org/) GUI toolkit >= 4.1.1   
- [PyPubSub](https://pypi.org/project/PyPubSub/) Python Publish-Subscribe Package. 
- [requests](https://pypi.org/project/requests/) 
- [pip](https://pypi.org/project/pip/) 
- [ffmpeg](https://ffmpeg.org/) >= 5.1  (a build with `fontconfig` enabled is required)
- [ffprobe](https://ffmpeg.org/ffprobe.html) for multimedia streams analysis - should be included with FFmpeg.   
- [ffplay](http://ffmpeg.org/ffplay.html) for files playback - should be included with FFmpeg.   

### Optionals

- [FFcuesplitter](https://github.com/jeanslack/FFcuesplitter) >= 1.2.0
> FFcuesplitter is a Python library for extracting and splitting audio tracks using CUE files.
>
> You can install it by typing `python -m pip install ffcuesplitter` or by installing the Debian file available in the [repository](https://github.com/jeanslack/FFcuesplitter/releases/tag/v1.2.0)


***

### Gnu/Linux
- Use your package manager to install the packages dependencies, for example, on Ubuntu/Linux Mint/Debian and derivatives you can install them like this:
```
# apt install ffmpeg python3-pip python3-pypubsub python3-requests python3-wxgtk4.0
```    
If you can't install `python3-wxgtk4.0` (wxPython-Phoenix) with the official package manager or want a more updated version of that, looking for it [here](https://extras.wxpython.org/wxPython4/extras/linux/) and find the folder name of the Linux distro that most closely matches the one you want to install on, and decide if you want the gtk3 or gtk2
port of wxPython. Then read how to [Install wxPython-Phoenix using pip](https://wiki.wxpython.org/How%20to%20install%20wxPython#Installing_wxPython-Phoenix_using_pip).

Here is an example for installing wxPython gtk3 on Ubuntu 20.04: 
```
$ python3 -m pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/ubuntu-20.04 wxPython
```
Consider creating a [virtual environment](https://docs.python.org/3/tutorial/venv.html) first.
***

### MS Windows
* Install a compatible version of [Python3 >= 3.11](https://www.python.org/downloads/windows/) for your architecture.
* Consider creating a [virtual environment](https://docs.python.org/3/tutorial/venv.html)
* Use pip to install required dependencies: `py -m pip install wxpython pypubsub requests` and optionally `ffcuesplitter`.
* Download and unzip a compatible version of [FFmpeg](https://www.ffmpeg.org/download.html) for your architecture using the statically compiled binaries and use them locally. Ensure that the build you are downloading has been compiled with `fontconfig` enabled. You can link them from Videomass setup dialog on "FFmpeg" tab or during wizard setup.

***

### Mac OS X
* I suggest using a third party package manager like [Homebrew](https://brew.sh/) or [Macport](https://www.macports.org/) to install Python3 >=3.11, pip3 and FFmpeg. But you can also use the [Mac OS X installers](https://www.python.org/downloads/mac-osx/) available on the official Python web page, which should also include the pip tool. You may also want to use statically compiled FFmpeg binaries from https://www.ffmpeg.org/download.html and link them from Videomass setup dialog on "FFmpeg" tab or during wizard setup.
* Ensure that the build you are downloading has been compiled with `fontconfig` enabled.
 
### You may also see: 
* [Installation using pip](https://github.com/jeanslack/Videomass/wiki/Installation-using-pip)   
* [Run Videomass from source code](https://github.com/jeanslack/Videomass/wiki/Run-Videomass-from-source-code), you should also manually install the remaining dependencies: `python3 -m pip install PyPubSub requests` and optionally `ffcuesplitter`.