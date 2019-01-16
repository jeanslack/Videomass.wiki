## MacOs
On MaOS, Python3 is not installed by default. The most convenient way to get Python3 is to use the [homebrew](https://brew.sh/) tool. However, homebrew uses the "Command Line Tools" installed on your machine. By default, OS X does not ship with this tool, and you need to manually install it. One way to install it is to install Xcode, and it will install these commands as well. But, Xcode is heavy (in filesize), and unless you are a developer, you won’t have any need for it. Well, you can do it by just installing the command line tools only:
```
xcode-select --install  
```
When this is finished, you can install homebrew!
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
### wxPython-Phoenix installation

Proceed to install wxPython4.x (Phoenix) with pip3 command tool.
```
$ pip3 install -U wxPython
```
And finally install FFmpeg. There are different ways to get FFmpeg, we consider only two here.   

- By homebrew (the simply and secure way)

### wxPython-Classic installation

wxPython-Classic is not available from Python Packagin Index (Pypi) and it will most probably be 
more convenient to install it with **homebrew**.   
If you already install **homebrew**, than proceed to install wxPython with brew tool.
```
$ brew install wxpython
```

### FFmpeg Installation

There are different ways to get FFmpeg, we consider only two here.   
 
- By homebrew (the simply and secure way):   

Before installing FFmpeg you could take a look at this interesting explanation of its homebrew compilation options:   
<https://gist.github.com/clayton/6196167>   

Or search for the options you want to enable on homebrew:   
<https://formulae.brew.sh/formula/ffmpeg>    

Otherwise, get this command for enable all options:   
```
brew install ffmpeg --with-chromaprint --with-fdk-aac --with-fontconfig --with-freetype --with-frei0r --with-game-music-emu --with-libass --with-libbluray --with-libbs2b --with-libcaca --with-libgsm --with-libmodplug --with-librsvg --with-libsoxr --with-libssh --with-libvidstab --with-libvorbis --with-libvpx --with-opencore-amr --with-openh264 --with-openjpeg --with-openssl --with-opus --with-rtmpdump --with-rubberband --with-sdl2 --with-snappy --with-speex --with-tesseract --with-theora --with-tools --with-two-lame --with-wavpack --with-webp --with-x265 --with-xz --with-zeromq --with-zimg
```
- By download the precompiled static binary files:   

Go at this page <https://ffmpeg.zeranoe.com/builds/macos64/static/>, download your prefered file, then extract the archive.
Inside the 'bin' folder you find the ffmpeg, ffprobe and ffplay binaries already to use with the terminal app or by Videomass3.
Now, you can copy and paste all the 'bin' folder to '/Videomass3/MAcOsxSetup/FFMPEG_BIN/', or you can set the path later on Videomass3.   

Also, If you want to get separately the ffmpeg, ffprobe and ffplay installers statically compiled and ready to install, you can download them at the following site:

<http://www.evermeet.cx/ffmpeg/>   
<http://www.evermeet.cx/ffprobe/>   
<http://www.evermeet.cx/ffplay/>

Note, however, that they may have limitations for reasons related to distribution (such as lack of AAC support)