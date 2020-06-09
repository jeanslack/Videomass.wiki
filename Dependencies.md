### Essentials dependencies
   
- [Python >=3.7](https://www.python.org/)
- [wxPython-Phoenix](https://wxpython.org/) GUI toolkit.   
- [PyPubSub](https://pypi.org/project/PyPubSub/) Python Publish-Subscribe Package.   
- [pip](https://pypi.org/project/pip/) On Windows and MacOS it is included with Python3.7   
- [ffmpeg](https://ffmpeg.org/) >= 3.2   
- [ffprobe](https://ffmpeg.org/ffprobe.html) for multimedia streams analysis - should be included with FFmpeg.   
- [ffplay](http://ffmpeg.org/ffplay.html) for files playback - should be included with FFmpeg.   
- [youtube-dl](https://pypi.org/project/youtube_dl/) to download videos from the web   

### Optional 
- [mpv](https://mpv.io/) for previewing URLs in different formats and qualities.   
- [atomicparsley](http://atomicparsley.sourceforge.net/) if you want to embed thumbnail in audio file

***

### Gnu/Linux
- Make sure you have installed `python3` >=3.7 
- Use your package manager to install `ffmpeg (which also includes ffprobe an ffplay)`
- Use your package manager to install `pip` for python3 (pip3) 
- Use your package manager to install `wxPython-Phoenix`

e.g on Ubuntu/Linux Mint/Debian and derivatives you can install them with:   
```
~# apt install ffmpeg python3-pip python3-wxgtk4.0
```    
> If you can't install `python3-wxgtk4.0` (wxPython-Phoenix) with the package manager or want a more updated version of that, looking for it [here](https://extras.wxpython.org/wxPython4/extras/linux/) and find the folder name of the Linux distro that most closely matches the one you want to install on, and decide if you want the gtk3 or gtk2
port of wxPython. Then read how to [Install wxPython-Phoenix using pip](https://wiki.wxpython.org/How%20to%20install%20wxPython#Installing_wxPython-Phoenix_using_pip).
>
> Here is an example for installing wxPython gtk3 on Ubuntu 20.04:   
```
~$ python3 -m pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/ubuntu-20.04 wxPython
```
Done! You are now ready to [install Videomass with pip](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-Python-pip) where the other dependencies will be automatically resolved.

> <ins>**Note**</ins> If you don't install Videomass with pip but you just want to [start Videomass](https://github.com/jeanslack/Videomass/wiki/How-to-start-Videomass) directly from the source code you should also manually install the remaining dependencies:
```
~$ python3 -m pip install youtube_dl PyPubSub
```

***

### MS Windows
* Download and install a compatible version of Python3 >=3.7 for your architecture: https://www.python.org/downloads/windows/
* Download and unzip a compatible version of FFmpeg for your architecture using the statically compiled binaries from https://ffmpeg.zeranoe.com/builds/ and use them locally. You can link them from Videomass setup dialog on "Executable paths" tab.
* Choose one of the ways to download [mpv](https://mpv.io/) player from https://mpv.io/installation/ and place the executable on one of the user paths set in the environment variables, so that mpv can be called with the command line, or set the path of the executable from the Videomass setup dialog on the "Executable paths" tab, so that you can use mpv from any user path.
* [Finally, install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-Python-pip)

***

### MAcOS
 * On MacOS you can use a third-party package manager like [Homebrew](https://brew.sh/) or [Macport](https://www.macports.org/) to install Python3.7, FFmpeg and optionally [mpv](https://mpv.io/) player. Instead, if you want download the statically compiled binaries of FFmpeg from  http://www.evermeet.cx/ffmpeg/ you can link them from Videomass preferences dialog on "Executable paths" tab.
* [Finally, install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-Python-pip)
