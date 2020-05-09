### Essentials dependencies
   
- [Python >=3.7](https://www.python.org/)
- [wxPython4](https://wxpython.org/) GUI framework.   
- [PyPubSub](https://pypi.org/project/PyPubSub/) Python Publish-Subscribe Package.   
- [pip](https://pypi.org/project/pip/) On Windows and MacOS it is included with Python3.7   
- [ffmpeg](https://ffmpeg.org/) >= 3.2   
- ffprobe, for multimedia streams analysis should be included with FFmpeg.   
- ffplay, for files playback should be included with FFmpeg.   
- [youtube-dl](https://pypi.org/project/youtube_dl/) to download videos from the web   

### Optional 
- [mpv](https://mpv.io/) for previewing URLs in different formats and qualities.   


***

#### Gnu/Linux
Make sure you have installed Python> = 3.7, then install wxPython4 with your [package manager (https://en.wikipedia.org/wiki/Package_manager).   
You can try using the following search terms:
   
`python3-wxgtk`  
 
If you can't find it with the package manager, try looking for it [here](https://extras.wxpython.org/wxPython4/extras/linux/) and try installing wxPython4 using the pip tool as explained in the following wiki:
<https://wiki.wxpython.org/How%20to%20install%20wxPython> 

#### MS Windows
Note that an installer is available for Windows and contain everything you need to be used in standalone mode, without the need for anything else: https://sourceforge.net/projects/videomass2/files/   

Minimum requirements are: Microsoft Windows 7 x86_64 or later (64-bit architectures only)   

...But if you want to proceed with an installation from scratch, read the rest here:

* Download and install a compatible version of Python3.7 for your architecture: https://www.python.org/downloads/windows/
* Download a compatible version of FFmpeg for your architecture and install it manually or use the statically compiled binaries from https://ffmpeg.zeranoe.com/builds/ and use them locally. You can link them from Videomass preferences dialog on "Executable paths" tab.
* Choose one of the ways to download [mpv](https://mpv.io/) player from https://mpv.io/installation/ and place the executable on one of the user paths set in the environment variables, so that mpv can be called with the command line, or set the path of the executable from the Videomass setup dialog in the executable paths tab, so that you can use mpv from any user path.
* [Finally, install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-pip-tool)

#### MAcOS
Note that an installer is available for MacOS compatible with **Mojave**, **High Sierra** and **Sierra**. It contain everything you need to be used in standalone mode, without the need for anything else: https://sourceforge.net/projects/videomass2/files/   

Minimum requirements are: Sierra x86_64 or later (64-bit architectures only)   

...But if you want to proceed with an installation from scratch, read the rest here:   

* On MacOS you can use a third-party package manager like [Homebrew](https://brew.sh/) or [Macport](https://www.macports.org/) to install Python3.7, FFmpeg and optionally [mpv](https://mpv.io/) player. Instead, if you want download the statically compiled binaries of FFmpeg from  http://www.evermeet.cx/ffmpeg/ you can link them from Videomass preferences dialog on "Executable paths" tab.

* [Finally, install Videomass with pip command](https://github.com/jeanslack/Videomass/wiki/Installing-from-PyPi-with-pip-tool)
