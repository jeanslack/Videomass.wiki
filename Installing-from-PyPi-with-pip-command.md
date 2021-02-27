Videomass is hosted on [PyPi (Python Package Index)](https://pypi.org/project/videomass/) and has the wheels for all Operative Systems that support Python. This means that you can quickly and easily installing Videomass with the [pip](https://pypi.org/project/pip/) command independently of the used operating system.   

On MS-Windows and Mac-OS, when you install Videomass using [pip](https://pypi.org/project/pip/), the [wxPython-Phoenix](https://pypi.org/project/wxPython/), [PyPubSub](https://pypi.org/project/PyPubSub/), [youtube_dl](https://pypi.org/project/youtube_dl/) and [requests](https://pypi.org/project/requests/) packages will be auto-installed.   

On Gnu/Linux and FreeBSD only [PyPubSub](https://pypi.org/project/PyPubSub/), [youtube_dl](https://pypi.org/project/youtube_dl/) and [requests](https://pypi.org/project/requests/) packages will be installed, not wxPython (the reason can be found [here](https://wxpython.org/pages/downloads/)).   
So, on <ins>Linux and FreeBSD</ins> you should install wxPython-Phoenix manually using your official package manager or using pip to install a [specific version of wxPython](https://extras.wxpython.org/wxPython4/extras/linux/) compatible with your system.   
***
Before proceeding visit the [Installing and Dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-and-Dependencies) page, as not all dependencies will be installed automatically with the pip command.
***  

Once you have the pip installed you can use it to install Videomass.

`python3 -m pip install -U videomass` 

Or uninstall it

`python3 -m pip uninstall videomass`

> <ins>**Note:**</ins>
> - On Linux and FreeBSD a launcher should be even created in the application 
launcher of your desktop environment.   
> - On Mac-Os and MS-Windows open a console and just type 
`videomass` command to start Videomass.   
    
***