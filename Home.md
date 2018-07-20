Welcome to the betacell-consortium wiki!

Here are instructions for accessing and using the data management system for the pancratic betacell consortium.

# Where to find it

The data management system is currently located at https://pbcconsortium.isrd.isi.edu

## Getting access

You will need to log into the site to use the system.  You can use your USC ITS account to get to the system.  However, you will need to be registered.  

To register to use the system, follow the registration instructions here: [Accessing PBC Data](https://github.com/informatics-isi-edu/betacell-consortium/wiki/Accessing-PBC-Consorium-Data)

Database high level overview
================================
![](https://raw.githubusercontent.com/informatics-isi-edu/betacell-consortium/master/PBC%20table%20schema%20diagram.png)

Data model
==========
* Dataset: represents a unit of data collected and submitted to the PBC betacell site. Typically, a dataset represents a whole or a logical unit of an investigation (i.e., a study within an overall investigation/project).
* Experiment (a.k.a., assay): represents a an experiment at a fine-grained unit of detail. It is intended to broadly cover multiple "bioinformatics" (i.e., sequencing or array) and imaging (i.e., various forms of microscopy) assay types. An experiment will generally be conduct on multiple biological replicates. An experiment may reference another experiment as its "control."
* Biosample: represents the biosample used in an study. There may be many biosamples in a dataset and biosamples are generally grouped together and associated with an Experiment as a collection of biological replicates. Note that FaceBase does not collect physical tissue samples. The 'biosample' here is only the metadata used to describe the physical samples used in your experiments.
