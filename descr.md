## TUNE Description

TUNE operates on WAV audio files by extracting and sequentially processing time intervals named 'snapshots'. User can define snapshot time duration, and a processing time range between start time and stop time within the audio file. Snapshots may be separated by a given skip time, or may be overlapping. 

![snapshot_scheme](https://github.com/user-attachments/assets/7d5a1d1b-b2ea-4b66-974b-650aa120554c)

For each snapshot, power spectrum is obtained using the Welch's modified periodogram method, and an average is computed over all snapshots. The resulting average spectrum is presented as sound pressure levels (SPL), either over full bandwidth (broadband) or averaged in decidecade bands (formerly one-third octave bands), or as full-bandwidth (broadband) power spectral density (PSD). User defines FFT parameters (n. of points, overlap, windowing) which have an effect on spectral frequency resolution and decidecade band limit precision.

Input data may be filtered before processing, either highpass, lowpass, or both (bandpass), with user-defined cut frequencies.

If input audio file has more than one channel, each is treated independently. Other audio properties (file duration, sampling rate, bit depth) are recognized and processing is done accordingly.

To obtain absolute pressure levels, a calibration file in text format is required with column-wise series of (frequency,sensitivity) pairs in standard units Hz, dB re 1 V/microPa (alternatively, the latter may be expressed as a scale factor in Pa). At least three values are required for arbitrary frequencies within a range at least partially containing the frequency range of interest: missing values are linearly interpolated or extrapolated assuming a constant value outside the specified range.

