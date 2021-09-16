***
**Before continuing, make sure you have installed at least the [required dependencies](https://github.com/jeanslack/Videomass/wiki/Installing-dependencies)**

> the following examples are applied on the terminal of a Linux distribution, but they can also be done on [FreeBSD](https://www.freebsd.org/), [MacOs](https://en.wikipedia.org/wiki/MacOS) and [MS-Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) in a similar way. 
***  

Videomass can be run without installing it, just download [Source Code](https://github.com/jeanslack/Videomass/releases/latest/download/) or the latest development [Snapshot](https://github.com/jeanslack/Videomass/archive/refs/heads/master.zip) or by cloning Videomass from git repository `$ git clone https://github.com/jeanslack/Videomass.git`
   
1. If *.tar.gz*:   
`$ tar -zxvf Videomass-2.7.0.tar.gz`  

2. If *.zip*:   
`$ unzip Videomass.2.7.0.zip`  

3. Browse inside the Videomass folder:   
`$ cd Videomass-2.7.0`   

4. Execute the Videomass launcher:   
`$ python3 launcher`   

Videomass can also be run in interactive mode with the Python interpreter too, always within the same unpacked directory or cloned directory:      
```Python
$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from videomass3 import vdms3
>>> vdms3.main()
``` 

