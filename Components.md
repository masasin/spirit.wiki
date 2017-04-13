This repository contains the four main components of the project, each with its own page.

The Jupyter notebooks in the [`notebooks`](../blob/master/notebooks) directory are primarily for exploration, and are included here for completeness.
They do not get updated, and may lag behind the latest changes in structure or details.

### SPIRIT
[[Wiki]](Spirit)
The crux of the project.
It lives in the [`src/ros/spririt`](../blob/master/src/ros/spirit) directory, and contains the entire ROS portion. 

In order to run it, follow the [checklist](Spirit#checklist) on the [SPIRIT page](SPIRIT).
Note that this does not attempt to gather any data, but instead enables the user to interface with the motion capture system and fly the drone.

### Data collection 
[[Wiki]](Data-collection)
The code for collecting the data is in the [`src/data`](../blob/master/src/data) directory.
It consists of a command line tool to record the relevant data into bagfiles, a script to convert the bagfiles into CSV for easier offline analysis, and a web interface to collect user responses to a survey and NASA-TLX results.

The experimentation phase also included video recording using OBS.
Note that, at the time of writing, there was no way to programmatically start and stop a recording session.
As such, this operation must still be done manually.

### Data analysis and visualization
[[Wiki]](Data-analysis-and-visualization)
The [`src/analysis`](../blob/master/src/analysis) directory contains a tool to properly load and parse the generated CSV files; it is not called directly. It is also possible to perform Bayesian Estimation Supercedes the *t* test (BEST) and *t* test analysis.

The [`src/visualization`](../blob/master/src/visualization) directory contains [`latexify.py`](../blob/master/src/visualization/latexify.py), a lightweight `matplotlib` wrapper which allows easier figure generation and `.pgf` plot exporting; [`plot_tools.py`](../blob/master/src/visualization/plot_tools.py), which provides convenience functions for the various types of plots to be generated; and [`plot_thesis.py`](../blob/master/src/visualization/plot_thesis.py), which creates the actual plots.

### Thesis
[[Wiki]](Thesis)
All the files for the thesis are contained in the [`reports/thesis`](../blob/master/reports/thesis) directory.

Before building, please run the analysis suite in order to generate the PGF plots to be included.
On first build, you need to use `make full` to generate the necessary files.
For changes in the glossary to be reflected, `make refs` needs to be run.
Otherwise, `make` is usually enough.