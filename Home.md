# Implementation
This documents how the layer identification process works
# Training
The training function uses a set of images to train a Gaussian Mixture Model (GMM) on what different layer thicknesses look like. 

Each image in the target folder is first preprocessed. The image is put through a bilateral filter to reduce noise. Then, the filtered image is flattened. Thus the image X pixels wide, Y pixels tall, and with 3 colors values for each pixel becomes an array with XY rows and 3 color values in each row. In this form, the pixel data is fed to a Gaussian Mixture Model, which sorts the pixels into two clusters. For these cropped images of flakes, the two clusters have always been the flake and the substrate. Then, it assumes that the cluster with more pixels is the substrate. While this might not be true if you crop the image of the flake extremely tightly, this always worked for all images I used. So, this creates a mask, as shown for the flake below. 

![Example flake](https://raw.githubusercontent.com/LukeStMarie/GMM-layerID/main/Example%20Images/CroppedFlake_original.png)
![enter image description here](https://github.com/LukeStMarie/GMM-layerID/blob/main/Example%20Images/CroppedFlake_mask.png?raw=true)

This mask doesn't need to be perfect, because it just gets used for subtracting the background. Using only the pixels designated as substrate, a 2D polynomial surface is fitted to these pixels. This surface is then subtracted from the filtered image. The result is an image like the one shown below.

![enter image description here](https://github.com/LukeStMarie/GMM-layerID/blob/main/Example%20Images/CroppedFlake_subtracted.png?raw=true)

The preprocessing of this image is now complete. This preprocessing is repeated for every image in the training set. The preprocessed images are then concatenated into one array containing all the pixel data of all the images. This array is then fed to a GMM. This GMM sorts the pixels into a number of clusters determined by the user. The user should look at the images they are using in the training set, and see how many different layer thicknesses are present overall. For example, if the images contain monolayer, bilayer, and trilayer flakes, plus bare substrate, then 4 different thicknesses are present so 4 should be used as the cluster number.

The clusters produced by the GMM are designated 0, 1, 2, and 3 (for a 4 cluster GMM), but which number is associated with which thickness is random, so the clusters are sorted by their green value. The greenest cluster is designated 0, and so on. For graphene on SiO2, this makes the substrate cluster 0, monolayer cluster 1, and so on, but this might not work as well for other materials. The cluster parameters are then saved to a file.

## Testing

   The `testing` function uses the cluster parameter file to determine the layers present in a test image. It loads the parameters from the file and puts them into a GMM. Then, for each image in the target folder, it does the same preprocessing steps used in `training`. The background-subtracted image is fed into the GMM. The pixels in the image are each given a value according to the layer number designations created during the training phase.  This produces an image like the one below.

![enter image description here](https://github.com/LukeStMarie/GMM-layerID/blob/main/Example%20Images/CroppedFlake_layerID.png?raw=true)

However, pixels that do not match any of the clusters are given a different value. Thus, debris, residue, and other "junk" is sorted away. The next image shows a full, uncropped image containing "junk", which shows up as yellow in the layer identification image.

![enter image description here](https://github.com/LukeStMarie/GMM-layerID/blob/main/Example%20Images/LargeFlake_original.png?raw=true)
![enter image description here](https://github.com/LukeStMarie/GMM-layerID/blob/main/Example%20Images/LargeFlake_layerID.png?raw=true)

At this point, the layer ID image is a 2D array. Each value in the array is a 0 if that pixel belongs to the substrate, a 1 if it belongs to the monolayer cluster, etc. While nothing more has been implemented yet, I can imagine that it would be easy to code something that, for example, looks for images that have large areas of ones, meaning large monolayer flakes.