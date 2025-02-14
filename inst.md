## TUNE Installation notes

TUNE executable is developed under Matlab (R) environment and packaged as
a Windows (R) standalone application requiring Matlab runtime v. 9.5 (R2018b). 

The recommended procedure is to use the installer file "TUNE***_Installer_web.exe" (*** = version number),
which detects if Matlab runtime is present, and if necessary downloads it automatically
from the web before installing TUNE. Options are given during installation for selecting
target folders and desktop shortcut. A web connection is required to use this installer:
if needed, offline installation may still be done using a different installer (see below).

As an alternative, installation may proceed in two steps: firstly, by freely downloading
and installing Matlab runtime, then by copying and launching the plain executable file "TUNE.exe"
from an arbitrary folder. In this case, a web connection is needed only for the first step.
This method is however discouraged as multiple copies of the executable file may coexist with different
versions, leading to problems when interacting with auxiliary files as well as with Matlab runtime.

### Installation procedure - recommended

Launch the installer file "TUNE***_Installer_web.exe" (*** = version number)
then follow the instructions. User is prompted to select installation folders 
for executable and runtime.
If Matlab full program or runtime is not present or is installed with version(s)
different than v. 9.5, this runtime is installed using a proper separate target 
folder, possibly along with the existing one(s).  The installer skips runtime install 
if Matlab runtime v. 9.5 is detected, considerably reducing installation time. 
Note that some Matlab versions later than v. 9.5 may still support v. 9.5 runtime.
Installing v. 9.5 runtime alongside with existing full installations of much earlier
Matlab versions, or highly customized installations, is unchecked and discouraged 
as conflicts may arise between the two which may lead to execution hangup.

Runtime download size is about 800 MB, which may require quite some time on slow 
connections.

### Installation procedure - alternative (not recommended)

Alternatively, prior to installing TUNE, download and install the Windows version 
of MATLAB Runtime for R2018b from the following link on MathWorks website:

    http://www.mathworks.com/products/compiler/mcr/index.html
   
Once the runtime is successfully installed, TUNE executable file may be copied to
and launched from any folder. Note however that in this case no uninstall feature
shall be available.

### Offline installation

As of v. 5.14, another option is offered to install TUNE on a PC with no available
web connection using a totally standalone installer "TUNE***_Installer_runtime.exe" 
(*** = version number) which includes the required runtime. This installer (large
file, about 1 GB) may be copied to and launched from any folder on any PC meeting
system requirements.

### Launching TUNE application

TUNE is started as a normal Windows application by double-clicking on it.
When starting for the first time, some additional time may be required to configure
Matlab runtime in the background, as if starting a regular full Matlab session.


### Uninstalling/reinstalling TUNE

If installed using the recommended procedure, TUNE may be uninstalled using Windows 
standard system tool. Note that uninstalling TUNE
does not uninstall Matlab runtime, which should be done separately.

Reinstalling TUNE does not require to reinstall Matlab runtime if already present.

Existing TUNE versions should be uninstalled before installing a new one.

### Further info

For more information about MATLAB Runtime and MATLAB Runtime installer, see 
"Distribute Applications" in MATLAB Compiler documentation in the MathWorks 
Documentation Center.

For information on application deployment terminology, go to

    http://www.mathworks.com/help 
    
and select 

    MATLAB Compiler > Getting Started > About Application Deployment > 
    Deployment Product Terms 
    
in the MathWorks Documentation Center.

