## Limitations

Each time TUNE is launched, a full Matlab session starts in the background loading a large number of libraries 
which may take up to one or two minutes on a PC with limited memory or processor speed (see system requirements for
recommended ones). To reduce this mostly unnecessary burden, latest runtime versions were intentionally avoided so that TUNE
might still be used well enough on legacy PCs.

A certain time delay - typically tens of seconds - is also found when 'Run' is issued for the first time on a PC with no
accelerated graphics card. However, no further delay appears on repeated 'Run' within the same session.

Output file names contain creation time in HH:MM format. Files will be overwritten with same filenames if multiple 'Run'
are issued within one minute. To avoid loss of results, it is necessary to wait at least
one minute between two runs if both results are to be kept. 
Note however that logfile is updated in append mode and always keeps track of every single run with time tags including seconds.

Filtering waveforms may take quite some time when cutoff frequencies are very low or 
for very long snapshots: if waiting time becomes excessive, the only chance is
to stop processing by closing TUNE main window.

## Known bugs

Most illegal options or parameter values raise an error and stop execution. There may still
be some cases where an unusual combination of parameters or badly formed input data cause
internal Matlab errors: these will cause silent execution hangup, in which case the only way
is to quit program clicking the icon on main window titlebar. Note however that in these cases
an error description should appear in logfile, so it is suggested to keep it on for debugging
in 'detailed' or 'debug' mode (though the latter may be time-consuming as it requires user interaction). 

Handling of figure windows is still a bit awkward: some issues are listed below.

1. When user clicks while processing is ongoing on one figure window, including 'info' window, it may happen that for some time this window
'steals focus' so that current plot is erroneously drawn on that figure instead of the right one. To avoid this,
it is advisable to move or resize figure windows sparingly until processing has ended.
Closing an active figure window during processing may also cause unpredictable behaviour. 
All this only affects output data display and not their processing or file save.

2. Repeated run only refresh figures for currently selected SPL, PSD options: if one option is deselected and
run is issued again, the corresponding figure will not be deleted and will still show previous plot, which may be
confusing. It is advisable to manually close unwanted figures before repeating run using less options.

3. Figures of newly selected SPL, PSD options on a repeated run with 'Free size & pos' option firstly appear
with default size and position: the latter is screen center by default, which may be odd for certain 
virtual screen arrangements extending over multiple displays. Anyway, afterwards any ill-positioned 
figure may be moved and resized as needed.

