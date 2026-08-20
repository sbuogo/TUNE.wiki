## TUNE Description

TUNE operates on WAV audio files by extracting and sequentially processing time intervals named 'snapshots'. User can define snapshot time duration, and a processing time range between start time and stop time within the audio file. Snapshots may be separated by a given skip time, or may be overlapping. 

![snapshot_scheme](https://github.com/user-attachments/assets/7d5a1d1b-b2ea-4b66-974b-650aa120554c)

For each snapshot, power spectrum is obtained using the Welch's modified periodogram method, and an average is computed over all snapshots. The resulting average spectrum is presented as sound pressure levels (SPL), either over full bandwidth (broadband) or averaged in decidecade bands (formerly one-third octave bands), or as full-bandwidth (broadband) power spectral density (PSD). User defines FFT parameters (n. of points, overlap, windowing) which have an effect on spectral frequency resolution and decidecade band limit precision.

To obtain absolute pressure levels, a calibration file in text format is required with column-wise series of (frequency, sensitivity) pairs in standard units Hz, dB re 1 V/microPa. Alternatively, sensitivity may be replaced by calibration factor in Pa. At least three values are required for arbitrary frequencies within a range at least partially containing the frequency range of interest: missing values are linearly interpolated or extrapolated assuming a constant value outside the specified range.

Input data may be filtered before processing, either highpass, lowpass, or both (bandpass), with user-defined cut frequencies.

If input audio file has more than one channel, each is treated independently. Other audio properties (file duration, sampling rate, bit depth) are recognized and processing is done accordingly.

### Graphical User Interface

![tune512_quick](https://github.com/user-attachments/assets/35a6e11d-8751-4529-8d21-856c3de601da)

User interacts with the program by a window with controls for setting processing options and parameters (see above). As a miniumum, input and output folders and a calibration file must be selected. Optionally, a setup file may be loaded containing all other parameters, which are then automatically updated. Issuing 'Run' begins processing each WAV file found in input folder using calibration file and options and parameters as shown on main window. During normal operation no user interaction is needed: figures appear on screen showing intermediate results as they are available, then final results. Figures may be freely moved and resized during and after processing. If options are selected, results are saved to output folder as graphics files (JPEG format) or as numeric text files. An optional logfile may be created storing processing details. Parameters may be saved to setup file, either on a new file or overwriting an existing one.
