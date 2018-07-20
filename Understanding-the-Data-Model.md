

### Data model

If you are submitting data to PBCConsortium, we recommend that you begin by reviewing our data model. Key concepts and relationships:

- Project: represents a research project (e.g., a x-ray tomography, computational modeling.)
- Person: a directory of persons (name, email, etc.)
  - a person is related to the project as an investigator or a member
- Dataset: represents a unit of data collected and submitted to the PBC Consortium site. Typically, a dataset represents a whole or a logical unit of an investigation (i.e., a study within an overall investigation/project).
- Experiment (a.k.a., assay): represents a an experiment at a fine-grained unit of detail. It is intended to broadly cover multiple "bioinformatics" (i.e., sequencing or array) and imaging (i.e., various forms of microscopy) assay types. An experiment will generally be conduct on multiple biosample. An experiment may reference another experiment as its "control."  
- Protocol: A protocol is the description of what steps are takes to create the data for an experiment. 
- Specimen: represents a biological unit from different type of cell line (i.e., EndoC beta cell) with a number of cells. A specimen can be used to create multiple biosample for different type of experiment. Specimen request can be submit from the PBCConsoritum website. The request is handle by the culture team at USC Bridge institute.  
- Biosample: represents the biosample used in an study. There may be many biosamples in a dataset and biosamples are generally grouped together and associated with an Experiment. In the PBC consortium, biosamples are typically from a specimen entity with capillary number and position.


Here is an example to show how all these things fit together.  Kate is in charge of a xray-tomorography project. Every so often she goes to LBL to collect a dataset.  She does this by defining a bunch of experiments, where each experiment is desribed by the treatment and its concentration (i.e. the protocol).  She also has a bunch of biosamples, each of which is described by the cell line, capillary number and position in the capillary in which its contained.

MORE HERE

### Vocabulary

At present, vocabulary terms are managed by the Hub. If you cannot find a term
you need in order to describe your data, please contact [PBC Slack channel](https://pbcconsortium.slack.com/).

We are currently working on a major overhaul of our vocabulary terms and data structures. We will 
update this documentation when the revised vocabulary is released on the site.

### Data types

Most data files in PBC Consortium should be associated with a biosample entity. If you are submitting sequencing, array, or imaging data, it must be recorded in the following classes of entities and associated with a biosample entity.
- Sequencing Data: "raw" sequencing data (fastq files). These must be gzipped and use the '.fastq.gz' file extension. If you use the common naming scheme to indicate the sequence read number, 'example_1.fastq.gz' or 'example_R2.fastq.gz', the system will automatically extract the read number from the file name.
- Processed Data: data that are derived from sequencing data through a particular pipeline. Usually fastqc reports (.fastqc.tgz or .fastqc.zip), count files (.count), measures in tab-separated format (.tsv), and of course alignment mapping files (.bam) and indexes (.bam.bai).
- Track Data: data that are derived from sequencing or processed data and used in genome browsers, such as BED (.bed), bigBed (.bb), and bigWig (.bw) files.
- Array Data: "raw" microarray data (CEL files). These must be gzipped and use the '.CEL.gz' file extension.
- Imaging Data: high-resolution 3D or 2D imaging data, such as micro-CT accepted in NIfTI format gzipped (.nii.gz), confocal or other microscopy sources in TIFF or OME-TIFF (.tiff or .ome.tiff), and other sources in JPEG (.jpg or .jpeg).
- Surface Model / Mesh Data: 3D surface models (a.k.a., "polygon mesh" files) that are generally derived from hard tissue imaging data. Currently, we only accept Wavefront OBJ format and it must be gzipped (.obj.gz). If you want these files to be visible online in the Hub's online mesh viewer, we strongly advise that you limit the size of any model (which may include more than one obj.gz mesh object) to under 10 MB. The entire model must be downloaded to the user's browser in order to view, and therefore larger models can be prohibitively time consuming to download for users on slower networks. Multiple mesh data entities can be associated with each imaging data entity. Note that _human subjects_ "mesh" files are handled through a completely separate and secure data upload process and released only under approval of our Data Access Committee (DAC).
- Thumbnails: smaller images that give a representation of imaging data. These thumbnails are displayed online in the Hub's data browser and do not require login for users to view and therefore a good way of showing users enough about the images to encourage them to login (or signup) and download your data.  Multiple thumbnails can be associated with each imaging data entity.

Finally, the site allows for an "other" or "generic" files category for the dataset. However, this is only to be used for data files that fall outside of the above categories. Please do not submit any of the above data types in this general "file" category. For example, a good use for the generic file category is a spreadsheet that gives additional measures about your imaging or sequencing experiment that are relevant across your entire dataset and are not specific to any one experiment or biosample or file.

Thumbnails can also be uploaded and displayed directly on the main page of your dataset. In order for a thumbnail to appear on the main page of your dataset, you need to reference your dataset from the thumbnail record's "dataset" field *and* you need to set the "Show On Dataset" field to "True."

Thumbnails, Tracks, and Surface Models (excluding human subjects data) are publicly available without login to the site.

### Database high level overview

![](https://raw.githubusercontent.com/informatics-isi-edu/betacell-consortium/master/PBC%20table%20schema%20diagram.png)
