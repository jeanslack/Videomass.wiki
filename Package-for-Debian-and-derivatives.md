
***
**Before continuing, make sure you have installed at least the [required dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-and-Dependencies)**
***

- To create a *python3-videomass.deb* package for your Debian or Debian based distribution you need to download the latest [Videomass sources code](https://github.com/jeanslack/Videomass/releases).

    - First extract the *.tar.gz* or *.zip* archives just you downloaded:   
    `~$ tar -zxvf Videomass-2.7.0.tar.gz`   
    `~$ unzip Videomass.2.7.0.zip`  

    - Browse inside the Videomass folder:   
    `~$ cd Videomass-2.7.0`    

> <ins>**Note:**</ins>   
>
> If you want cloning Videomass from repository make sure you have installed `git`, then clone Videomass with:
> ```
> ~$ git clone https://github.com/jeanslack/Videomass.git
> ```

- Install the following tools:   
`~# apt-get update && apt-get install python3-all fakeroot youtube-dl`   
`~$ python3 -m pip install setuptools stdeb`   

- To generate both source and binary packages type:   
`~$ python3 setup.py --command-packages=stdeb.command bdist_deb`   

- Install python3-videomass_version_all.deb_ in the new _deb_dist_ directory:   
    - Loggin with root privileges as follow:   
    `~$ su -`   
    - install .deb package:   
    `~# dpkg -i python3-videomass_version_all.deb`   

- To generate a source packages only:   
`~$ python3 setup.py --command-packages=stdeb.command sdist_dsc`   

#### Resources:

- <https://pypi.python.org/pypi/stdeb>
- <http://shallowsky.com/blog/programming/python-debian-packages-w-stdeb.html>
