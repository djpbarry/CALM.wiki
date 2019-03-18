## Introduction
Particle Mapper is a plug-in developed for the [FIJI/ImageJ](http://fiji.sc) platform to map the distribution of sub-cellular protein expression. Inputs can be single images or stacks. The software provides the functionality to achieve this in a number of different ways. For example, [in a recent publication](http://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1007117), Particle Mapper was used to analyse the distribution of foci and quantify colocalisation in images similar to those shown below (DAPI left, proteins of interest centre and right):

![C1-Viruses.lif - KB4_1_10h_1-1.png](https://bitbucket.org/repo/AEKraX/images/1552957781-C1-Viruses.lif%20-%20KB4_1_10h_1-1.png) ![C2-Viruses.lif - KB4_1_10h_1-1.png](https://bitbucket.org/repo/AEKraX/images/1468268479-C2-Viruses.lif%20-%20KB4_1_10h_1-1.png) ![C3-Viruses.lif - KB4_1_10h_1-1.png](https://bitbucket.org/repo/AEKraX/images/475902658-C3-Viruses.lif%20-%20KB4_1_10h_1-1.png)

Any results shown below correspond to the above images.

## User Interface

Upon selecting _Particle Analysis > Particle Tracker_ from the _Plugins > CALM_ menu, the user is asked to select the input stacks. Each slice in the input stacks is interpreted as a different field of view and each stack is interpreted to be a separate channel. It is expected that the fields of view are in the same order in each channel.

An interface is then presented, through which various parameters (described below) may be set:

![ParticleMapper.png](https://bitbucket.org/repo/AEKraX/images/3976383801-ParticleMapper.png)

Primary input images:
* Nuclei: must be a binary image (black and white), with cell nuclei in black (pixel value = 0) against a white background (pixel value = 255), such as that below:

![Nuclei Mask-1.png](https://bitbucket.org/repo/AEKraX/images/3730651370-Nuclei%20Mask-1.png)

* Protein distribution to be quantified: this is the primary signal of interest that the user is interested in analysing.

Excluding cells based on expression threshold:
* Use threshold image: select this to only include cells with an expression level above a certain threshold.
* Select threshold image: the image used to evaluate the above threshold.
* Retain cells above threshold: select to include cells above the the specified threshold. Otherwise, cells below the threshold are included and those above excluded.
* Specify threshold level %: the threshold level of expression, expressed as a percentage of the fluorescence intensity of the brightest cell in the image.

Analysis of protein distribution:
* Attempt to isolate foci: attempt to detect distinct protein puncta.
* Quantify entire distribution: perform a statistical analysis of the protein distribution within the cell.
* Plot distribution from nucleus: plot the distances of detected foci from cell nuclei.

Foci distance histogram - only relevant if _Attempt to isolate foci_ has been selected:
* Minimum Value: minimum distance value to be plotted on foci distance histogram - a negative value implies a foci is detected within the nucleus.
* Maximum Value: the maximum distance value plotted on the foci distance histogram.
* Number of bins: number of bins used in the foci distance histogram.

Colocalisation - only relevant if _Attempt to isolate foci_ has been selected:
* Colocalise foci: attempt a colocalisation analysis of foci detections.
* Select image for colocalisation: the image used for colocalisation analysis of detected foci.

Cell-cell junction analysis:
* Extract fluorescence profiles: extract the fluorescence intensity profiles between bordering cells.
* Align junctions according to: junction intensity profiles need to be aligned with each other such that they can be averaged. This image is used as the reference for that alignment, so it should be an image of a cell-cell junction marker, such as E-cadherin.
* Extract junction profiles from: the image from which cell-cell junction intensity profiles will be extracted.

Results:
* Results can be output on a cell by cell or image by image basis.

When the _OK_ button is clicked, if _Attempt to isolate foci_ has been selected, the user is presented with the particle detection dialog - an explanation of the various parameters in this dialog are listed [[https://bitbucket.org/djpbarry/particle-analysis/wiki/Particle%20Tracker|here]].

Finally, a dialog opens for the user to specify the directory in which outputs are to be written. Once a valid directory is provided, the analysis proceeds.

## Results

Each slice is in the input stacks has its results presented in a separate folder. The contents of the results folders depends on what options were selected in the user interface.

Always Produced:
* Nuclei Mask - a binary image of the detected cell nuclei
* Image-Cell Boundaries: an illustration of region boundaries constructed based on the position of cell nuclei. These boundaries represent the estimated location of cell boundaries:

![Image-Cell Boundaries1-1.png](https://bitbucket.org/repo/AEKraX/images/61046197-Image-Cell%20Boundaries1-1.png)

* rois - a FIJI/ImageJ ROI zip file, corresponding to the cell regions above.

If "Use threshold image" was selected:
* Image-Cell Boundaries: a second illustration of cell boundaries is produced, highlighting which cell regions meet the specified threshold criteria.

![Image-Cell Boundaries-1.png](https://bitbucket.org/repo/AEKraX/images/214318125-Image-Cell%20Boundaries-1.png)

If "Quantify entire distribution" was selected:
* fluoresence_distribution_data.csv: provides information on the mean and standard deviation of the intensity of the signal of interest in the different cell regions.
* MeanFluorescenceIntensity: shows the variation of mean signal intensity as a function of distance from the cell boundary.

* Image-Cell fluorescence map: mean fluorescence intensity of cells meeting threshold criteria:

![Image-Cell Fluorescence Map-1.png](https://bitbucket.org/repo/AEKraX/images/1059291062-Image-Cell%20Fluorescence%20Map-1.png)

If "Attempt to isolate foci" was selected:
* Foci Detections 1: image of detected foci in cells that meet threshold criteria. The associated foci labels are contained in foci detections 1_labels:

![Foci Detections 1-1.png](https://bitbucket.org/repo/AEKraX/images/3862891124-Foci%20Detections%201-1.png)

* Foci-Nuclei Associations: illustration of which foci have been assigned to which cell based on nuclear positions:

![Foci-Nuclei Associations-1.png](https://bitbucket.org/repo/AEKraX/images/4018686230-Foci-Nuclei%20Associations-1.png)

* particle_coordinates: coordinates of detected foci.

If "Plot distribution from nucleus" was selected:
* distance map: euclidean distance map based on nuclear positions. Used to estimate distance of foci to nuclear boundary:

![Distance Map-1.png](https://bitbucket.org/repo/AEKraX/images/2442233751-Distance%20Map-1.png)

* foci_distance_data: number, mean intensity and mean distance of foci detected for each cell
* foci_distance_histogram: distribution of foci distances from nuclear boundary for all cells
* individual_distances: individual distance of every particle for each cell

If "Colocalise foci" was selected:
* Foci Detections 2: similar to Foci Detections 1 above, image of detected foci in channel selected for colocalisation analysis. Only cells that meet threshold criteria are shown.
* colocalisation_data: colocalisation data for each cell, showing % foci colocalisation, spearmans and pearsons correlation coefficients.

If "Extract fluorescence profiles" was selected:
* Junction-Junction Profiles: Series of 1D images showing fluorescence intensities along a straight line between two nuclei. The image names correspond to the cell indices.
* Cell-cell associations: shows where in the image those line profiles were derived from.

Because most of the pictorial outputs are simple monochrome images, the user can combine them to generate custom multi-channel illustrations of the results, such as the following:

![Result of RGB.png](https://bitbucket.org/repo/AEKraX/images/1141129923-Result%20of%20RGB.png)

## Future Development

The principle limitation of the software at present is the inability to analyse 3D datasets. A new plugin, called GIANI, which will also include a more user-friendly interface, is currently under development to address this shortcoming. 