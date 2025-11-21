## Install the Oasys App in your system 

Download the App Oasys2.0 [here](https://anl.box.com/s/mpo043riyt6x4vb7p0mxxo6xknmcxy7n) (MacOS >= 14.0), running on python 3.13.9.

## Fix the App attributes

**After installing and running the application for the first time, a popup with the message: "Oasys2.0 is damaged and can't be opened. You should move it to the trash." could appear.**

To fix the problem, open a terminal (Applications-->Utilities-->Terminal):

<img width="882" height="442" alt="Screenshot 2025-11-17 at 10 28 14 AM" src="https://github.com/user-attachments/assets/142051f7-1ac4-44d6-8dfe-85f85c22d7fe" />

and type the following command:

```
xattr -d com.apple.quarantine /Applications/Oasys2.0.app
```

## Fix Rosetta attributes (MacOS >= 15)

Right-click the app and select Get Info. In the "Get Info" window, deselect "Open using Rosetta". A restart of the computer could be required.

Then, you should be able to run the application normally.