Downloading data.

Get the latest version of the bedbug tools.

pip install --upgrade git+https://github.com/fair-research/bdbag@dev_branch_1_5

After the pip install completes, you need to initialize the bdbag tools by typing:

bdbag --version

You will also need derive-auth which you can get here:
[deriva-tools](https://drive.google.com/open?id=1eVgxeLimTkoEu8_pFKp3IAdDyAGnRVaM)

Then you do need to:
1. Create a collection with the data you want in it.
2. Hit the export/BDBag (Holey) option.
3. You will get back an identifier for the resulting back in the form of ark:/99999/fk41IHWQvT5XSjb
4. From the command line type:

      ``bdbag ark:/99999/fk41IHWQvT5XSjb``

    This will result in a zip file being created directory you run bdbag from.  Look for the file name, it will be something like "Collection.zip"
    Then type:
 
     ``bdbag Collection``

     ``bdbag --validate full --fetch missing``

5. The files that you want will now be on your local machine.