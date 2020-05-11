Videomass is a [point and click](https://en.wikipedia.org/wiki/Point_and_click) type Python based graphical interface, it can be run without installing by un-tarring the source package and executing the "launcher" script inside the un-tarred/un-zip directory. Just go with the terminal (on Unix) or PowerShell (on MS-Windows) inside the unzipped directory and run the launcher: 

`python3 launcher`   

Videomass can also be run in interactive mode with the Python interpreter, always within the same unpacked directory:      

`>>> from videomass3 import Videomass3`   
`>>> Videomass3.main()`   

This can also be done when installing Videomass with [pip](https://pypi.org/project/pip/), only that you no longer need to place yourself in any directory. Keep in mind that on Linux a launcher should be created in the application launcher of your desktop environment when installing Videomass with pip.   

On other systems such as Mac-Os and MS-Windows you will have to start the terminal or PowerShell respectively to run Videomass; once started just write `videomass`. But if the command still doesn't work, you can start Videomass in interactive mode with the Python interpreter, as seen above.

