## Build distribution for Windows, MacOsX, Linux, Unix
-----------------
The following explanation regards how to making a Videomass [pure Python wheels](https://packaging.python.org/guides/distributing-packages-using-setuptools/#pure-python-wheels) 
(source distribution and a build distribution) for [Python Package Index (PyPi)](https://pypi.org) 
to support both Python 2 and 3.

What we are going to get is a binary (build distribution) compatible with Python2 and one compatible 
with Python3, and also a source package useful for any re-compilation. Both binaries will have the 
extension .whl, which is the packaging standard for PyPi, and can also be installed with the pip tool.

Let's make sure you have the following tools for Python2:  

- **pip2** or **python-pip**, The PyPA recommended tool for installing Python packages   

- **wheel** or **python-wheel**, The wheel project provides a "bdist_wheel" 
command for setuptools. The files wheel can be installed with "pip2".  

..and the following tools for Python3:

- **pip3** or **python-pip3**, The PyPA recommended tool for installing Python packages   

- **wheel** or **python-wheel**, The wheel project provides a "bdist_wheel" 
command for setuptools. The files wheel can be installed with "pip3".   

- Download the [Videomass](https://github.com/jeanslack/Videomass) 
TAR or ZIP sources and extract the archive.   

- With a terminal window positioned inside to decompressed folder.

- To get a distribution package compatible with Python2, type:

```
python2 setup.py sdist bdist_wheel
```

In the dist folder you find a source distribution (videomass-x.x.x.tar.gz) and
a build distribution (videomass-x.x.x-py2-none-any.whl). You can install the 
build distribution with **pip** command:   
```
cd dist
pip2 install videomass-x.x.x-py2-none-any.whl
```

- To get a distribution package compatible with Python3, type:   
```
python3 setup.py sdist bdist_wheel
```

In the dist folder you find a source distribution (Videomass-x.x.x.tar.gz) and
a build distribution (Videomass-x.x.x-py3-none-any.whl). You can install the 
build distribution with **pip3** command:   

```
cd dist
pip3 install Videomass-x.x.x-py3-none-any.whl
```
