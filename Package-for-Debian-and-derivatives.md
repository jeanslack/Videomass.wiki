
*** 
### This wiki page explains how to:   
- **Make a Videomass [`debian source package`](https://wiki.debian.org/Packaging/SourcePackage) from upstream source code (for distribution)**
- **Build and install a `.deb` file in your Debian or derivative OS** 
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
- Clone videomass repo   
    `$ git clone https://github.com/jeanslack/Videomass`   
    
- Or (optionally) download a certain release (substitute `v?.?.?` with tag release)   
    `$ git clone --depth 1 --branch v?.?.? https://github.com/jeanslack/Videomass`   

- Browse into Videomass root directory   
    `$ cd Videomass/`

- Make a source distribution tarball   
    `$ python3 setup.py sdist`     

- Now we are ready to work with the **Debian source packaging** (substitute `?.?.?` with version in use)    
    `$ cd dist/`   

- Use **debmake** command to create the debian packaging structure   
     `$ debmake -a videomass-?.?.?.tar.gz -b:python3`
    
- Browse into videomass directory   
     `$ cd videomass-?.?.?/`
 
- Edit `debian/changelog` file inside `videomass-?.?.?` and replace `UNRELEASED` row with specified Debian release e.g. `unstable`, `bionic`, `focal`, etc. then save it.

- To generate a debian source package type:   
    `$ debuild -S` (you could add the `-sa` option to digitally sign)    

- Instead, to make a .deb file (aka binary package) type:    
    `$ debuild -b` (you could add the `-sa` option to digitally sign)   

    > <ins>**Important:**</ins>  
    >
    > Do this on the same source package for each target distribution i.e Debian, Ubuntu, Mint, etc.   
    > **Do not distribute** precompiled binary files (.deb) for all debian or derivative versions. 
   
- This installs it   
    `$ cd ..`   
    `$ sudo dpkg -i python3-videomass_?.?.?-1_all.deb`     

#### Resources:
- https://wiki.debian.org/SimplePackagingTutorial
- https://wiki.debian.org/CreatePackageFromPPA#Install_the_Debian_SDK
- https://wiki.debian.org/Python/LibraryStyleGuide
