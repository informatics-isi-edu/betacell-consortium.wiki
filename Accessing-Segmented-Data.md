The PBC Consortium data model contains segmented versions of various data sets. These segmented data can be viewed directly on the site or downloaded so they can be viewed locally using a tool such as Imaris.  

A little understanding of how the data are organized will help you to find the segmented data you are looking for.  There are three elements to the segmented data: The model, the segment files and the replicant.  A surface model is defined by one or more segment files.  For each file, you can set parameters such as the color and opacity. Surface models are then collected to a replicant, (in our case a biological replicant) which represents the use of a specimen in an experiment. 
So if you want to look at the how segmented data is grouped together, you look at the surface model, if you want to see the data, you look at a replicant.  

To get a good view of what models are available,  go to the navigation bar and select *browse/models*

![select](https://github.com/informatics-isi-edu/betacell-consortium/blob/master/wiki_images/surface-models/select_model.png)

If you use the navigation menu and go to browse/surface models you will see all of the available models.
![facet](https://github.com/informatics-isi-edu/betacell-consortium/blob/master/wiki_images/surface-models/facet.png)

You can use the faceted filtering on the left to zero in on the models you are interested in.  The facets on the left hand side narrow down  the model you are interested in based on cell line, treatment, or other attributes.

At that point you have two options:

1.  If you select the value in the “Replicant” column you will be taken to the replicant page which includes an interactive visualization of the model as well as providing access to details about other data that is associated with the observation, including the source MRC files (The icons in the left actions column let you look at and adjust details of the model).

![model](https://github.com/informatics-isi-edu/betacell-consortium/blob/master/wiki_images/surface-models/model.png)

2. If you would like to use the files on your own computer, hit the button tabled “Export” from the model list.  This will cause all of the models that you have selected to be put into an archive file (a zip file) and downloaded into your computer.  These are big, so it may take a few minutes to download.  Once it is complete you will find all of the OBJ files along with other related data in the directory named “data.”  Files are downloaded in a robust orginization we call [BDBags](https://github.com/fair-research/bdbag), which you may find interesting.