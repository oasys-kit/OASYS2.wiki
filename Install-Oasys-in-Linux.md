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

<img width="732" height="530" alt="Screenshot 2025-11-17 at 10 36 54 AM" src="https://github.com/user-attachments/assets/00cba5c4-5bf9-4993-997d-07e0eeb7d8b9" />
