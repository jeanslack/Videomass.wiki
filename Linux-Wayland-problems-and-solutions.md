### Linux Wayland Issues

> [!NOTE]
> On some Wayland-based Linux desktop environments, tooltips or certain UI elements may not render or behave properly.

#### Temporary Workaround (Terminal)
You can launch Videomass by forcing the X11 backend via `GDK_BACKEND=x11`:

* **Installed package:**
  ```bash
  GDK_BACKEND=x11 videomass
  ```
* **Local source code:**
  ```bash
  GDK_BACKEND=x11 python3 launcher.py
  ```

---

#### Permanent Solution (`.desktop` Launcher)
If you installed Videomass via a package manager, you can make this change permanent in your application menu without needing root permissions or risking your changes being overwritten during future updates:

1. Copy the system `.desktop` file to your local user directory:
   ```bash
   cp /usr/share/applications/videomass.desktop ~/.local/share/applications/
   ```
2. Open `~/.local/share/applications/videomass.desktop` with a text editor and replace the `Exec=videomass` line with:
   ```ini
   Exec=env GDK_BACKEND=x11 videomass
   ```
   *(Note: Using `env` ensures full compatibility across all Freedesktop-compliant desktop environments such as GNOME, KDE Plasma, and XFCE).*

This way, Videomass will always start using the X11 backend whenever you launch it from your desktop menu.
