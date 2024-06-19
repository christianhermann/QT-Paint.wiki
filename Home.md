![2024-06-03 11_28_40-QT-Paint](https://github.com/christianhermann/QT-Paint/assets/89738195/93d0c060-51b8-42cd-ac4f-6710661fca46)

## Installation
### Requirements
#### Hardware
About 750MB of free space.
#### Software
R 4.2.3 must be installed. [Download from CRAN](https://cran.r-project.org/bin/windows/base/old/4.2.3/R-4.2.3-win.exe)    
Java 64 bit version must be installed. [Download from Java.com](https://www.java.com/en/download/windows_manual.jsp)
### Installer
Use [Inno Setup](https://jrsoftware.org/isdl.php#stable) to create an executable installer from the R project using the _rInno.R_ script followed by the Chanalyze.iss_.     
[Node.js](https://nodejs.org/en/download/package-manager) might be needed to succesfully create the installer.
### Other
It is recommended to use a local harddrive.   
The first startup might take some minutes depending on the used computer

## Workflow

1. Import a current time curve through one of the import buttons.
    *  The data needs to be comma seperated and have the following columns (Sweep, Time, InwardCurrent, OutwardCurrent, ...). The names can be variable.
2. Calculate offset corrected current density values. Once calculation is done, a plot will be created in the plot tab.
3. Use the input fields on the bottom left to create "pharmaceuticals application lines". The start and end numbers are refering to the sweep, not the time. The height is refering to the current density. 
4. Adjust plot parameters
5. Save the plot