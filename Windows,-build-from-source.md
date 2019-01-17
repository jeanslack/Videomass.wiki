## Installing required dependencies   
----------------- 

- Download the latest release of the Python2.7 for your architecture from [python.org](https://www.python.org/downloads/) and
install it. For your convenience, I recommend that you install for all users and check all the options offered by the installer.     
  
- Download the latest release of wxPython3 toolkit for python 2.7 compatible with your system architecture from 
[souceforge.net](https://sourceforge.net/projects/wxpython/files/wxPython/3.0.2.0/) and install it for all users and check all the options offered by the installer. 

- Download the static version of FFmpeg binaries for your system architecture from <https://ffmpeg.zeranoe.com/builds/>, then extract the archive. Inside the *bin* folder 
you will find the FFmpeg's executables: ffmpeg.exe, ffprobe.exe and ffplay.exe 
(the extensions depends to your system settings or preferences).  

You may be interested the following explanation:
<https://video.stackexchange.com/questions/20495/how-do-i-set-up-and-use-ffmpeg-in-windows>

## Build a Redistributable Package    
-----------------
- Download the [Videomass](https://github.com/jeanslack/Videomass) TAR or ZIP sources and extract the archive.   

- To create a redistributable package, we will use the **setup.py** script in the source 
folder, with which we will use the **py2exe** tool to make a standalone package for Windows.

- To create a source and build distribution installable on any systems, we will use **sdist** 
and **bdist_wheel** in conjunction with the **setup.py**.

- Now download and Install the [py2exe](https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/) utility for python 2.7, if need update it and follow this [how-to](https://www.blog.pythonlibrary.org/2010/07/31/a-py2exe-tutorial-build-a-binary-series/).   

- Then open a dos window and position you in the Videomass folder you just unzipped and type:
```
python setup.py py2exe
```
A folder named 'dist' will be created where there will be the magic executable of Videomass.exe
