***
**Before continuing, make sure you have installed at least the [required dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-and-Dependencies)**
***
> <ins>**Note:**</ins>   
> - the following examples are applied on the terminal of a Linux distribution, but they can also be done on FreeBSD, MacOs and MS Windows in a similar way.   

Videomass can be run without installing it, just download and unzip the latest [source code](https://github.com/jeanslack/Videomass/releases) archive and executing the "launcher" script inside the directory: 
   
1. First extract the *.tar.gz* or *.zip* archives just you downloaded:   
`~$ tar -zxvf Videomass-2.7.0.tar.gz`   
`~$ unzip Videomass.2.7.0.zip`  

2. Browse inside the Videomass folder:   
`~$ cd Videomass-2.7.0`   

3. Execute the Videomass launcher:   
`~/Videomass-2.7.0$ python3 launcher`   

If you want cloning Videomass from repository make sure you have installed `git`, then clone Videomass with:
```
~$ git clone https://github.com/jeanslack/Videomass.git
```
Videomass can also be run in interactive mode with the Python interpreter too, always within the same unpacked directory or cloned directory:      
```
~$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from videomass3 import Videomass3
>>> Videomass3.main()
``` 

