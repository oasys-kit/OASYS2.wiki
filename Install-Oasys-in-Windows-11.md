## Installation Options 

1. Download the Installer program [here](https://anl.box.com/s/pan2149ztxwor9mmgn1fsmgsp2k6fceh). Double-click on the executable and follow instructions.

2. If anything fails, you can download a pre-packed, standalone folder [here](https://anl.box.com/s/2ym48tw8q3mdcox9632pac6tzat2eg91). Unzip the content anywhere. The compressed file contains a Oasys2 folder and a Oasys2.lnk link that will launch OASYS. 

##

High DPI displays may cause some problem to run Oasys. The solution is to override high DPI scaling behavior for the python executable of your Python installation:


1. Right-click ```<your Python3 installation root>\python.exe``` and select "Properties"
2. In the Compatibility tab, Click "Change high DPI settings"
3. Check "Override high DPI scaling behavior" and select "System (Enhanced)"
4. Click Ok and then Ok or Apply.
5. Repeat for the ```pythonw.exe``` executable.

<img width="659" height="466" alt="windows_high_dpi" src="https://github.com/user-attachments/assets/724b665d-b6ca-4e9d-9356-b8035af93659" />
