## TUNE release history

TUNE originates from a development project started in 2020. The aim was to improve existing Matlab (R) scripts for computing sound pressure levels of underwater sound recordings in specified time intervals and frequency bands, as required by best practices and regulations. Up to 2024, development code was circulated among CNR and ISPRA research groups progressively adding flexibility in execution, parameter choice and input data size and type.

Since the beginning, the program accepted one input audio file in WAV format and a text file with frequency-dependent calibration data. Output was initially on figure plots for each quantity (typically SPL, SEL in one-third octave bands, and broadband PSD), computed in hard-coded time interval and frequency bands; later on, options were added to repeat calculations by varying parameters interactively, also on multiple input files in a single run.

Earlier versions (under internal code name "UWNoiPro" up to version 4.6) were developed as scripts running under full Matlab environment. In view of deploying a standalone executable waiving the need to run a licensed Matlab installation, in 2024 starting from v. 5.01 a GUI (graphical user interface) was added so that only Matlab runtime was needed, which is distributed freely. An installer was provided from v. 5.05 which automatically downloads and installs runtime from the web if necessary. Matlab release R2018b was selected for runtime instead of later releases due to its less demanding system requirements, to enable a wider end-user deployment.

By the end of 2024, benchmarking was performed by comparing TUNE results on test audio files with those obtained by other software such as Raven (C) (https://www.ravensoundsoftware.com/) and Audacity (https://sourceforge.net/projects/audacity/), leading to first validated version 5.13 which was uploaded to GitHub for public deployment to end-users.


