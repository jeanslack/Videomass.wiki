## Build distribution for Windows, MacOsX, Linux, Unix
-----------------
The following explanation regards how to making a Videomass [pure Python wheels](https://packaging.python.org/guides/distributing-packages-using-setuptools/#pure-python-wheels) 
(source distribution and a build distribution) for [Python Package Index (PyPi)](https://pypi.org) 
to support both Python 2 and 3.

What we are going to get is a binary (build distribution) compatible with Python2 and one compatible 
with Python3, and also a source package useful for any re-compilation. Both binaries will have the 
extension .whl, which is the packaging standard for PyPi, and can also be installed with the pip tool.

Let's make sure we have the following tools for both Python2 and Python3:  

- [pip](https://pypi.org/project/pip/), The PyPA recommended tool for installing and removing Python packages   

- [wheel](https://pypi.org/project/wheel/), The wheel project provides a "bdist_wheel" command for setuptools. The files wheel can be installed with "pip" command.    

### building packages

- Download the [Videomass](https://github.com/jeanslack/Videomass) 
TAR or ZIP sources and extract the archive.   

- With a terminal window positioned inside to uncompress folder.

- To get a distribution package compatible with Python2 (plus a compressed source file), type:

```
python2 setup.py sdist bdist_wheel
```
- To get a build distribution compatible with Python3, type:   
```
python3 setup.py bdist_wheel
```
In the /dist folder you find a source distribution and two build distributions:   

**videomass-x.x.x.tar.gz**      
**videomass-x.x.x-py2-none-any.whl**      
**videomass-x.x.x-py3-none-any.whl**

-----------------
### Recommendations

It is strongly discouraged to install both distributions simultaneously. If you want 
to try Videomass for another version of Python, remember that you can install one at 
a time but only after uninstalling the previous one.   
   