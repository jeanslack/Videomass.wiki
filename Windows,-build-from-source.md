## Installing required dependencies   
----------------- 
### Python3
- Download the latest release of the Python3.7 for your architecture from [python.org](https://www.python.org/downloads/) and
install it. For your convenience, I strongly recommend that you install for all users and check all the options offered by the
installer.     
  
- With pip3 command install the latest release of wxPython4.x toolkit:

```
pip3 install -U wxPython
```

### Python2
- Download the latest release of the Python2.7 for your architecture from [python.org](https://www.python.org/downloads/) and
install it. For your convenience, I strongly recommend that you install for all users and check all the options offered by the
installer.     
  
- Download the latest release of wxPython3.0 toolkit for python 2.7 compatible with your system architecture from 
[souceforge.net](https://sourceforge.net/projects/wxpython/files/wxPython/3.0.2.0/) and install it for all users and check all the options offered by the installer. 

### FFmpeg
- Download the static version of FFmpeg binaries for your system architecture from <https://ffmpeg.zeranoe.com/builds/>, 
then extract the archive. Inside the *bin* folder you will find the FFmpeg's executables: ffmpeg.exe, ffprobe.exe and ffplay.exe 
(the extensions depends to your system settings or preferences).  

You may be interested the following explanation:
<https://video.stackexchange.com/questions/20495/how-do-i-set-up-and-use-ffmpeg-in-windows>

## Build a Redistributable Package    
-----------------
### On Python2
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

### On Python3

The following explanation is only for making a source distribution and a build 
distribution. The latter will have the extension .whl, which is the packaging 
standard for PyPi, and will be installed with the pip tool.   

Let's make sure you have the following tools:  

- **pip3** or **python-pip**, The PyPA recommended tool for installing Python packages   

- **wheel** or **python-wheel**, The wheel project provides a "bdist_wheel" 
command for setuptools. The files wheel can be installed with "pip3".   

Download the Videomass3 sources or the latest snapshot. Unzip the archive of 
the source folder and with a terminal window positioned inside the decompressed 
folder. Then type the following command:  

```
python3 setup.py sdist bdist_wheel
```
In the dist folder you find a source distribution (Videomass3-x.x.x.tar.gz) and
a build distribution (Videomass3-x.x.x-py2-none-any.whl). You can install the 
build distribution with **pip3** command:   

```
cd dist
pip3 install Videomass3-x.x.x-py3-none-any.whl

