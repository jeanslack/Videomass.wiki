## Installing required dependencies   
-----------------
Usually on the latest Gnu/Linux releases Python3 is also installed next to Python2.
So let's proceed with installing wxPython-Phoenix using pip3 command as explained 
in this guide <https://wiki.wxpython.org/How%20to%20install%20wxPython>   

Or install wxPython-Classic by your packager manager on your Linux ditribution.

Finally, let's to install FFmpeg also.

## Build a Redistributable Packages    
-----------------
If you want make a .deb binary package installable in your debian system, 
you need install those following tools first:
```
~# apt-get update && apt-get install python-all python-stdeb fakeroot
```
This will installs all the need dependencies, including python-setuptools. 
Then, go into Videomass unzipped folder with your user (not root)   

- To generate both source and binary packages type:

```
~$ python setup.py --command-packages=stdeb.command bdist_deb
```

The command above should create a _python-videomass_version_all.deb_ in 
the new _deb_dist_ directory, installable with   

```
~# dpkg -i python-videomass_version_all.deb
```

- To generate a source packages only:

```
~$ python setup.py --command-packages=stdeb.command sdist_dsc
```

#### Resources:

<https://pypi.python.org/pypi/stdeb>   
<http://shallowsky.com/blog/programming/python-debian-packages-w-stdeb.html>   


## Build distribution for Windows, MacOsX, Linux, Unix

First install the following tools:   

- **pip** or **python-pip**, The PyPA recommended tool for installing Python packages   

- **wheel** or **python-wheel**, The wheel project provides a "bdist_wheel" 
command for setuptools. The files wheel can be installed with "pip".   

```
python setup.py sdist bdist_wheel
```

In the dist folder you find a source distribution (videomass-x.x.x.tar.gz) and
a build distribution (videomass-x.x.x-py2-none-any.whl). You can install the 
build distribution with **pip** command:   

```
cd dist
pip install videomass-x.x.x-py2-none-any.whl
```