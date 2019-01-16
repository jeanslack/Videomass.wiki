## Build distribution for Windows, MacOsX, Linux, Unix
-----------------

### On Python2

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
```