The ``evaluation`` script in the repository allows to create ``Packet Recption Rate vs. Beacon Offset`` plots. The behavior of the script is controlled via an JSON file. The repository also contains an example JSON file:
```json
{
    "directory" : "/home/michael/Castalia/Simulations/test/results/",
    "plot" : {
        "title" : "Packet Reception Rate vs. Beacon Offset",
        "xlabel" : "Beacon Offset",
        "ylabel" : "Packet Reception Rate",
        "std" : true,
        "file" : "csma-csma.pdf"
    },
    "network-properties" : {
        "0" : "csma",
        "1" : "csma"
    }
}
```
The directory property points to the result directory which we want to consider for the evaluation (typically the directory where the ``*.sca`` files reside). The ``plot`` entry allows to control the title of the plot (``title``), the labels of x- and y-axis (``xlabel,ylabel``) and the filename (``file``) of the script. Please be aware of the fact that you can control the file type as well - if you want to create a png over a pdf, just put an ``png`` instead of an ``pdf`` at the end of the file name. The ``std`` property creates an mean+/-std plot, e.g.
 
![GTS/GTS Scenario](https://raw.githubusercontent.com/mfrey/cthulhu/master/gts-gts_std.png)

or an plot which fills the space between the min/max of the values and draws the average.

![GTS/GTS Scenario (Alternative)](https://raw.githubusercontent.com/mfrey/cthulhu/master/gts-gts.png)