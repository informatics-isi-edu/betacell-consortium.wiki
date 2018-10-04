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

      ``bdbag --materalize ark:/99999/fk41IHWQvT5XSjb``

5. The files that you want will now be on your local machine.

## Uploading Files

In order to upload files you need to follow a basic directory structure and naming convention.  The details of this workflow may change over time, but this is what will work right now.

1. We need to have a spreadsheet in CSV (comma separated value) format that lists all the bio samples that you have. Recall that the data model is that we have a dataset that has one or more experiments and each experiment consists of one or more biosamples, were each biosample is associated with a specimen.  We can then associate data with the bio sample. Here is a spreadsheet [template](footer.com).  