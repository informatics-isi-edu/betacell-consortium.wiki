Downloading data.

Get the latest version of the bedbug tools.

pip install --upgrade git+https://github.com/fair-research/bdbag@dev_branch_1_5

You will also need derive-auth

Then you do need to:
1. Create a collection with the data you want in it.
2. Hit the export/BDBag (Holey) option.
3. You will get back an identifier for the resulting back in the form of MINID:XX-XXXX
4. From the command line type:
     bdbag --validate --fetch MINID:XX-XXXX
5. The files that you want will now be on your local machine.
