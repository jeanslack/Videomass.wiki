## Installing required dependencies   
-----------------
Usually on the latest Gnu/Linux releases Python3 is also installed next to Python2.
So now we can choose to install wxPython-Phoenix using the pip3 command as explained in this guide:    

<https://wiki.wxpython.org/How%20to%20install%20wxPython>   

Or if installing wxPython-Classic by your packager manager of the your Linux ditribution.   
Or you could install both toolkits

And than, let's to install FFmpeg also.

## Build a Redistributable Packages on Debian   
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