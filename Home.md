## Welcome to the WISECONDOR Wiki

Hi, if you found this page you are probably looking for some additional information on WISECONDOR.

The algorithm used is described in the paper which can be found here:
[WISECONDOR: detection of fetal aberrations from shallow sequencing maternal plasma based on a within-sample comparison scheme](http://nar.oxfordjournals.org/content/early/2013/10/28/nar.gkt992.short)

For now, This page will just show some questions I've received on the script, which I'll answer to the best I can.

## FAQ

### I'm getting this Tk-something error:
>Plotting Z-Scores <br />
Traceback (most recent call last):<br />
  File "test.py", line 562, in <module><br />
    plotResults(sample,markedBins,kept,kept2,outputBase,zScoresDict,zSmoothDict,blindsDict)<br />
  File "test.py", line 344, in plotResults<br />
    ax = plt.figure(2)<br />
  File "/usr/lib/pymodules/python2.6/matplotlib/pyplot.py", line 254, in figure<br />
    **kwargs) <br /><br />
  File "/usr/lib/pymodules/python2.6/matplotlib/backends/backend_tkagg.py", line 90, in new_figure_manager<br />
    window = Tk.Tk()<br />
  File "/usr/lib/python2.6/lib-tk/Tkinter.py", line 1646, in __init__<br />
    self.tk = _tkinter.create(screenName, baseName, className, interactive, wantobjects, useTk, sync, use)<br />
_tkinter.TclError: no display name and no $DISPLAY environment variable<br />

This appears to show up on computers that do not have the Tcl/Tk toolkit installed, which is often the case on compute nodes (headless servers). An easy fix for this is to tell matplotlib to use another backend for its graphical work:

+ Open test.py
+ Find the list of imports, somewhere about line 25 to 35
+ Add these lines to the list: 
`import matplotlib`
`matplotlib.use('Agg')`
+ This fix was suggested by someone else, I need to look up your name but I'll credit you right here soon enough!

### I specified an output, the script runs without errors but there is nothing in the output directory
When specifiying the output for test.py, it assumes you provide it a path including a filename without an extension. The plots will take this path/file combination, add a dot, and add the plot type and pdf extension to it. As a result, providing a path such as `./output/` will result in output files such as `./output/.zscores.pdf`, which, in unix systems, end up being hidden because they start with a dot. Simply add a basic file name to the output path such as `./output/filename` and your files will show up. If you really need to see what hidden files you created, try pressing ctrl-h in a file browser to show hidden files.

### I get a nice text output in my terminal but I want to save this to a file instead
The script was written rather rapidly and this never really seemed a problem to me. If you want to save this text output, the usual Unix approach (directing the output to a file) should suffice:
`python test.py ./input.gcc ./output ./reference > ./output.txt`