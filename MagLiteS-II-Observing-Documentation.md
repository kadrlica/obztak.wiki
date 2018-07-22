### NOTE: ###
The current version of the documentation can be found here:
https://github.com/kadrlica/obztak/wiki/MagLiteS-II-Observing-Documentation

Introduction
------------

Welcome to the MagLiteS-II directory. This directory contains the tools for
scheduling Phase-II of the Magellanic Satellites Survey (2018A-0242).

Setup:
------
To setup the MagLiteS observing tools, source the setup script:

> ssh -X observer2
> cd /user/DECamObserver/kadrlica/maglites2
> source setup

This script should work with either bash (my favorite) or tcsh
(default on observer2). If the script works, you should see '(maglites)'
prepended to your prompt.

Scheduling:
-----------
You can schedule a full night using the 'schedule_nite' tool:

> schedule_night --help
> schedule_night -n 20180721

This should create a directory called '20180721', containing a set of
json files in chunks of 60 minutes. Once you have generated a set of
json scripts, you can plot the results with the 'plot_json' script:

> plot_json 20180721/*.json

You can use the '-o 20180721.gif' to plot faster and save the output to an animated gif:

> plot_json 20180721/*.json -o 20180721.gif

To reschedule a specific chunk of exposures, you can use the
'schedule_chunk' script:

> schedule_chunk --help
> schedule_chunk --utc "2018/07/22 06:00:00"

This should produce a single json script spanning 1 hour starting at
2018/07/22 06:00:00. Again, you can plot the results of this script
using 'plot_json'

> plot_json 20180722_06:00:00.json

When obztak schedules a chunk of exposures it checks the SISPI
database to see what fields have already been observed. However, it
does not have access to fields that are loaded on the SISPI queue but
have not been observed yet. To tell obztak to avoid scheduling
exposures from a previous chunk, you can pass that chunk into
'schedule_chunk':

> schedule_chunk --utc "2018/07/22 06:00:00" -c "20180722/20170222_05:08:30.json"

Here I have told obztak to avoid all fields that are in the
20180722_05:08:30.json file. Plot the output of the new file
20170208_06:00:00.json and see how it differs from the first time we
generated the chunk.

> plot_json 20170222_06:00:00.json

--- Scheduling Modes --- 

Currently, MagLiteS-II supports only the default scheduling mode. For details on older scheduling modes you can check out the old `maglites` directory.

Observation
-----------

Once you are satisfied with the quality of the scheduling scripts,
move them into the directory labeled 'scripts/survey'. Try to organize
the final scripts that you use into directories labeled by night. For
example, I put the scripts that I planned to execute on 20170221 into
'scripts/20170221'. Since I am paranoid, also write protect the
scripts after I move them:

> mv 20170221 scripts/survey/
> chmod a-w scripts/survey/20170221

To load a script into SISPI:
-> "Load Exposure Script" 
-> "Choose File" 
-> "/usr/remote/user/DECamObserver/ExposureScripts/User_scripts/2018A-0242"
-> Double click on the night and script that you want to load.

You can keep any notes about observations under the 'notes' directory.