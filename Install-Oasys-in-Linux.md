## Check/Install Python

OASYS2 will work with any Python >=3.11.8, <=3.13.9, but the last is recommended. If your system doesn't have any Python version compatible, please install it. We support only the official [Python.org](https://www.python.org/downloads/) distribution. OASYS2 could work with Anaconda, but we do not support it.

## Install OASYS2

We suggest to create a virtual environment:

```
python3 -m pip install virtualenv

python3 -m venv "<path to virtual environments>/oasys2"

source <path to virtual environments>/oasys2/bin/activate
```

Once the virtual environment is active:

```
python -m pip install oasys2
```
In addition, as optional library:
```
python -m pip install xraylib
```
 
### Start OASYS2

from your virtual environment:

```
python -m oasys2.canvas
```

On the welcome screen, click the button "Add-Ons" and install the required Add-ons.

<img width="732" height="530" alt="Screenshot 2026-04-23 at 3 15 55 PM" src="https://github.com/user-attachments/assets/dc089570-422c-4580-9a45-04e3522d9de2" />

### Create Desktop application and Link on Desktop

create the script ```start_oasys.sh```:

```
#!/usr/bin/env bash
set -euo pipefail

VENV="${VENV:-$HOME/venvs/oasys2}"

if [[ ! -f "$VENV/bin/activate" ]]; then
    echo "No virtualenv at $VENV" >&2
    exit 1
fi

# shellcheck disable=SC1091
source "$VENV/bin/activate"

exec python -m oasys2.canvas "$@"
```

Save it wherever is most convenient for you, then enter the following command in a Bash terminal: ```chmod +x start_oasys2.sh```.

Then, create ```~/.local/share/applications/oasys2.desktop```:

```
[Desktop Entry]
Type=Application
Name=OASYS2
Comment=OASYS2 Canvas
Exec=/home/<path to script>/start_oasys2.sh
Icon=/home/<path to icon>/oasys2.png
Terminal=false
Categories=Science;Education;
StartupNotify=true
```

Modify the paths to match the locations where you saved the script and placed the icon, which can be downloaded [here](https://anl.box.com/s/c04hm60zlq6ei47wwr5nkhwxsq0idsch).

On a Bash terminal, type:

```
chmod +x ~/.local/share/applications/oasys2.desktop
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

Then, type:

```
cp ~/.local/share/applications/oasys2.desktop ~/Desktop/
chmod +x ~/Desktop/oasys2.desktop
gio set ~/Desktop/oasys2.desktop metadata::trusted true   # GNOME/Nautilus
```

You should see the OASYS2 icon appear on your desktop. Double-click it to launch OASYS2.

<img width="388" height="150" alt="icon" src="https://github.com/user-attachments/assets/6264aaa8-3e94-4199-b731-6f900a099fff" />

