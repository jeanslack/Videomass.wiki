***
### Linux Wayland Issues 
- **On some Wayland-based Linux desktop environments, tooltips or some interface elements may not appear or function properly.** 
***

Launch Videomass by forcing the X11 backend:

* For installed package, use:

            `GDK_BACKEND=x11 videomass`

* For locale sources:

            GDK_BACKEND=x11 python3 launcher.py

If you installed Videomass via a package manager, you should have its .desktop file in your menu. In that file, replace `exec=videomass` with the following line:

        Exec=GDK_BACKEND=x11 videomass

This way, you avoid having to enter that line manually every time you launch the application.