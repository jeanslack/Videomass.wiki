### Essentials dependencies
   
- [Python](https://www.python.org/) >=3.6.9 <4.0
- [wxPython-Phoenix](https://wxpython.org/) GUI toolkit.   
- [PyPubSub](https://pypi.org/project/PyPubSub/) Python Publish-Subscribe Package. 
- [requests](https://pypi.org/project/requests/) >= 2.21.0 Requests is a simple, yet elegant HTTP library.  
- [pip](https://pypi.org/project/pip/) 
- [ffmpeg](https://ffmpeg.org/) >= 3.2  
- [ffprobe](https://ffmpeg.org/ffprobe.html) for multimedia streams analysis - should be included with FFmpeg.   
- [ffplay](http://ffmpeg.org/ffplay.html) for files playback - should be included with FFmpeg.   
- [youtube-dl](https://pypi.org/project/youtube_dl/) to download videos from the web   

### Optional   
- [atomicparsley](http://atomicparsley.sourceforge.net/) if you want to embed thumbnail in audio file

***

### Gnu/Linux
- Make sure you have installed `python3 >=3.6.9` 
- Use your package manager to install the following packages:   
   - `pip` for python3 (pip3)
   - `wxPython-Phoenix`
   - `ffmpeg` (which also includes ffprobe an ffplay)

e.g on Ubuntu/Linux Mint/Debian and derivatives you can install them with:   
```
# apt install ffmpeg python3-pip python3-wxgtk4.0
```    
> If you can't install `python3-wxgtk4.0` (wxPython-Phoenix) with the package manager or want a more updated version of that, looking for it [here](https://extras.wxpython.org/wxPython4/extras/linux/) and find the folder name of the Linux distro that most closely matches the one you want to install on, and decide if you want the gtk3 or gtk2
port of wxPython. Then read how to [Install wxPython-Phoenix using pip](https://wiki.wxpython.org/How%20to%20install%20wxPython#Installing_wxPython-Phoenix_using_pip).
>
> Here is an example for installing wxPython gtk3 on Ubuntu 20.04:   
```
$ python3 -m pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/ubuntu-20.04 wxPython
```
Use pip to [install Videomass](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-pip-command), dependencies will be auto-installed in according to setup.

> <ins>**Note**</ins> If you don't install Videomass with pip, but you just want to [start Videomass](https://github.com/jeanslack/Videomass/wiki/Start-Videomass-from-source-code) directly from the source code, you should also manually install the remaining dependencies:
```
$ python3 -m pip install youtube_dl PyPubSub requests
```

***

### MS Windows
* Download and install a compatible version of Python3 >=3.7 for your architecture: https://www.python.org/downloads/windows/
* Download and unzip a compatible version of FFmpeg for your architecture using the statically compiled binaries from https://ffmpeg.org/download.html#build-windows and use them locally. You can link them from Videomass setup dialog on "FFmpag" tab or during wizard setup.
* Finally, [install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-pip-command)

***

### Mac OS X
 * I suggest using a third party package manager like [Homebrew](https://brew.sh/) or [Macport](https://www.macports.org/) to install Python3 >=3.7, pip3 and FFmpeg. But you can also use the [Mac OS X installers](https://www.python.org/downloads/mac-osx/) available on the official Python web page to install Python, which should also include the pip tool. You may also want to use statically compiled FFmpeg binaries from https://ffmpeg.org/download.html#build-mac and link them from Videomass setup dialog on "FFmpag" tab or during wizard setup.
* Finally, [install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-pip-command)
