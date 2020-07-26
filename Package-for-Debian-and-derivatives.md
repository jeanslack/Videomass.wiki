
*** 
**This wiki page explains how to make a Videomass [`debian source package`](https://wiki.debian.org/Packaging/SourcePackage) for distribution and alternatively how to build and install a `.deb` file** 
***

**Required dependencies for building**: 
- Python >=3.7 <4.0
- python3-pip
- python3-setuptools
- python3-all
- debhelper
- dh-python
- devscripts
   
`$ sudo apt update && apt install python3-pip python3-setuptools python3-all debhelper dh-python devscripts`
***
- Download the [Videomass sources code](https://github.com/jeanslack/Videomass/archive/master.zip).

- Extract the *.zip* archive just you downloaded.         
    `$ unzip Videomass.master.zip`  
         
- Browse inside the unpacked folder   
    `$ cd Videomass-master`    

> <ins>**Note:**</ins>  
>
> If you want cloning Videomass from repository make sure you have installed `git`, then clone Videomass with:
> ```
> $ git clone https://github.com/jeanslack/Videomass.git
> ```

- First create a source distribution tarball    
    `$ python3 setup.py sdist`     

- Now we are ready to work with the **Debian source packaging** (substitute `?.?.?` with version in use)    
    `$ cd dist/`   
    `$ mv videomass-?.?.?.tar.gz videomass_?.?.?.orig.tar.gz`      
    `$ tar -xvf videomass_?.?.?.orig.tar.gz`   
    `$ cd videomass-?.?.?/`   
- Edit `debian/changelog` file inside `videomass-?.?.?` and replace `UNRELEASED` row with specified Debian release e.g. `unstable`, `bionic` or `focal`, etc. then save it.

- To generate a debian source package type:   
    `$ debuild -S` (you could add the `-sa` option to digitally sign)    

- Instead, to make a .deb file (aka binary package) type:    
    `$ debuild -b` (you could add the `-sa` option to digitally sign)  
    `$ cd ..`   
    This installs it   
    `sudo dpkg -i python3-videomass_?.?.?-1_all.deb`   
    > <ins>**Important:**</ins>  
    >
    > Do this on the same source package for each target distribution i.e Debian, Ubuntu, Mint, etc.   
    > **Do not distribute** precompiled binary files (.deb) for all debian or derivative versions.   

#### Resources:
- https://wiki.debian.org/SimplePackagingTutorial
- https://wiki.debian.org/CreatePackageFromPPA#Install_the_Debian_SDK
- https://wiki.debian.org/Python/LibraryStyleGuide
