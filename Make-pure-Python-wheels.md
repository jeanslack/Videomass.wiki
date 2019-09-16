## Build distribution for Windows, MacOsX, Linux, Unix
-----------------
The following explanation is intended exclusively for developers, it is not necessary for a simple installation. It concerns how to make a Videomass [pure Python wheels](https://packaging.python.org/guides/distributing-packages-using-setuptools/#pure-python-wheels) (source distribution and a build distribution) for [Python Package Index (PyPi)](https://pypi.org) 
to support Python3 only.

What we are going to get is a binary (build distribution) compatible with Python3, and also a source package useful for any re-compilation. The binary will have the extension .whl, which is the packaging standard for PyPi, and can also be installed with the pip tool.

Let's make sure we have the following tools for Python3:  

- [pip](https://pypi.org/project/pip/), The PyPA recommended tool for installing and removing Python packages   

- [wheel](https://pypi.org/project/wheel/), The wheel project provides a "bdist_wheel" command for setuptools. The files wheel can be installed with "pip" command.    

### building packages

- Download the [Videomass](https://github.com/jeanslack/Videomass) 
TAR or ZIP sources and extract the archive.   

- With a terminal window positioned inside to uncompressed folder and type:   
```
python3 setup.py sdist bdist_wheel
```
In the /dist folder you find a source distribution and an build distributions:   

**videomass-x.x.x.tar.gz**           
**videomass-x.x.x-py3-none-any.whl** 
   