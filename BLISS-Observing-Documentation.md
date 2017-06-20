Introduction
------------

Welcome to the observing documentation for the [Blanco Imaging of the Southern Sky (BLISS) Survey](https://www.noao.edu/noaoprop/abstract.mpl?2017A-0260).

Setup
------

#### Mountain Top

To setup the BLISS observing tools, source the setup script:
```
ssh -X observer2
cd /user/DECamObserver/kadrlica/bliss
source setup
```
This script should work with either bash (my favorite) or tcsh
(default on observer2). If the script works, you should see '(bliss)'
prepended to your prompt.

#### Fermilab Remote

To setup the BLISS observing tools, source the setup script:
```
kinit
ssh -X fnaldecamobserver@decam-cr-01.fnal.gov
cd /shared/bliss
source setup
```
This script works with bash (default on the remote machines). If the script works, you should see '(bliss)'
prepended to your prompt.

Scheduling
-----------
You can schedule a full night using the `schedule_night` tool:
```
schedule_night --help
schedule_night -n 20170207 --mode bliss
```
This should create a directory called `20170207`, containing a set of
json files in chunks of 60 minutes. Once you have generated a set of
json scripts, you can plot the results with the `plot_json` script:
```
plot_json 20170207/*.json
```
To create an animated gif called `20170207.gif`:
```
plot_json 20170207/*.json -o 20170207.gif
```

To reschedule a specific chunk of exposures, you can use the
`schedule_chunk` script:
```
schedule_chunk --help
schedule_chunk --utc "2017/02/08 06:00:00" --mode bliss
```
This should produce a single json script spanning 1 hour starting at
2017/02/08 06:00:00. Again, you can plot the results of this script
using `plot_json`
```
plot_json 20170208_06:00:00.json
```


When obztak schedules a chunk of exposures it checks the SISPI
database to see what fields have already been observed. However, it
does not have access to fields that are loaded on the SISPI queue but
have not been observed yet. To tell obztak to avoid scheduling
exposures from a previous chunk, you can pass that chunk into
`schedule_chunk`:
```
schedule_chunk --utc "2017/02/08 06:00:00" --mode bliss -c "20170207/20170208_05:07:33.json"
```
Here I have told obztak to avoid all fields that are in the
20170208_05:07:33.json file. Plot the output of the new file
20170208_06:00:00.json and see how it differs from the first time we
generated the chunk.
```
plot_json 20170208_06:00:00.json
```

Observation
-----------

Once you are satisfied with the quality of the scheduling scripts,
move them into the directory labeled `scripts`. Try to organize the
final scripts that you use into directories labeled by night. For
example, I would put the scripts that I planned to execute on 20170207
into `scripts/20170207`. 

To load a script into SISPI:
To load a script into SISPI:
1. Click "Load Exposure Script" 
2. Select "Choose File" 
3. Navigate to the directory `/usr/remote/user/DECamObserver/ExposureScripts/User_scripts/2017A-0260`
4. Double click on the night and script that you want to loa

You can keep any notes about observations under the 'notes' directory.

Last Resort
------------

If all else fails, there are a set of nightly backup scripts located in:
```
ls /user/DECamObserver/kadrlica/bliss/scripts/backup
20170208  20170219  20170317  20170502  20170601  20170604
20170213  20170220  20170413  20170530  20170602  20170701
20170214  20170307  20170414  20170531  20170603
```
If something goes wrong with the scheduling, you can use these scripts
as a last resort.

Night summary
-------------

Use the command `plot_nightsum` to produce some overivew plots at the 
end of the night.
```
plot_nightsum -n 20170214
```