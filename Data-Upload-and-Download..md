## Deriva Tools.

In order to do bulk upload and download, you will need to have some deriva tools installed on your computer.  For the time being, you will need to have a python environment as well, but this will change shortly.

We are using a data packaging tool called BDBag (Big Data Bags).  To get the latest version of this tool run the following command:

pip install --upgrade git+https://github.com/fair-research/bdbag@dev_branch_1_5

After the pip install completes, you need to initialize the bdbag tools by typing:

``bdbag --version``

You will also need to have the Deriva authentication agent and upload tool, which you can get from here:
[deriva-tools](https://drive.google.com/open?id=1eVgxeLimTkoEu8_pFKp3IAdDyAGnRVaM)

## Download

Downloading is a two step process.  In the first step, you will identify the data that you are interested in by creating a _Collection_.  Collections have version numbers, and globally unique identifiers, which promote reproducibility.  Once you have the collection defined, you can arrange to have the files in it located anywhere you want.  To enable this, we first create a list of files which we call a BDBag.  The BDBag promotes reproducibility in that it contains an exact list (or manifest) of files that it contains and their checksums.  To make it easy to share bags, we actually put them in the cloud and give you back an _identifer_ which names the bag.  From that, you can use our tools to find all of the pieces and copy them to your computer.  

Here are the steps you need to take:
1. Create a collection by going to Browse/Collection and select Create.
2. Once you have the collection, you can add files to it. View the collection and for whatever data type you wan, select the add button.  You can use the filtering features to pick exactly the data you want.
3. Hit the export/BDBag (Holey) option.  A holey bag is missing all the actual data, but includes information about how to retrieve it.
3. You will get back an identifier for the resulting back in the form of ark:/99999/fk41IHWQvT5XSjb.  Copy this down as you will need it.
4. Go to the directory on the computer where you want the data to be downloaded to.  Then type the command:

      ```bdbag --materalize ark:/99999/fk41IHWQvT5XSjb```

5. The files that you want will now be on your local machine.

## Uploading Files

In order to upload files you need to follow a basic directory structure and naming convention.  The details of this workflow may change over time, but this is what will work right now.

1. We need to have a spreadsheet in CSV (comma separated value) format that lists all the bio samples that you have. Recall that the data model is that we have a dataset that has one or more experiments and each experiment consists of one or more biosamples, were each biosample is associated with a specimen.  We can then associate data with the bio sample. Here is a spreadsheet [template](https://docs.google.com/spreadsheets/d/1ULxYmACrVtiCJ_10_OK4CxaqcWsAN_jaNHAGOJIT9SQ/edit?usp=sharing).
2. We are going to need to know what dataset, experiment and specimen to use for each biosample. Using the UI, you can create these.  You will need to write down the RIDs for each of them.  One convenient way to do this is to create the dataset and experiments, and then from the browse experiment page, just select export as CSV and you will get the list of the experiments and dataset.  
3. Now in the spreadsheet, create a row for each biosample.  The bio sample is identified by the carrier number (called capillary_number) and the position in the carrier (called sample_position).  For the dataset, experiment and sample columns, use the RIDs you got from the UI. Within a dataset, you cannot reuse the same capillary_number/position pair, so make sure that they are all different and also not the same as one that was already used.
4. Create a directory where you will get all your data collected. Lets call it UploadData for this example.  Here is the structure of the directories:
```
UploadData
├── assets
│   └── DS-1-A8J2
│       ├── EXP-1-A8J4
│       │   ├── proteomics
│       │   │   ├── foo_1_0.csv
│       │   │   └── foo_2_0.csv
│       │   └── tomography
│       │       ├── foo_500_1_pre_rec.mrc
│       │       ├── foo_500_2_pre_rec.mrc
│       │       ├── foo_500_3_pre_rec.mrc
│       │       ├── foo_501_1_pre_rec.mrc
│       │       └── foo_501_2_pre_rec.mrc
│       └── EXP-1-A8J6
│           ├── proteomics
│           │   ├── foo_4_0.csv
│           │   └── foo_5_0.csv
│           └── tomography
│               ├── foo_502_1_pre_rec.mrc
│               ├── foo_502_2_pre_rec.mrc
│               ├── foo_502_3_pre_rec.mrc
│               ├── foo_503_1_pre_rec.mrc
│               └── foo_503_2_pre_rec.mrc
└── records
    └── Beta_Cell
        └── Biosample.csv
```
Where you would replace DS-1-A8J2 with the Data set RID, and you would have a subdirectory for each experiment, using the experiment RID in the name.  So in this example, we have two experiments: 1-A8J2 and 1-A8J6.

You will copy the files that you want uploaded into the appropriate directories depending on if they are tomography or proteomics files.  Tomography files have to end with X_Y_pre_rec.mrc where the X and Y are the capillary number and position number you indicated in the spreadsheet.  Likewise, proteomics files must end with X_Y.csv.

5. You can now run the derive-upload tool.  The first time you run it you will need to configure it to use server pbcconsortium.isrd.isi.edu, and you can leave all of the defaults in place.
6. Use the login button to log onto the server.
7. In the upload tool, select Browse, and navigate to the directory structure you built.
8. Hit the scan button.  It should indicate if there are any problems in the structure of your directory.  If you get an error, fix it and then hit rescan.  You want everything to be _pending_.
9. Hit the upload button... sit back and wait for success.  If you see an error its probably because you either made a mistake in the spreadsheet or the file naming.