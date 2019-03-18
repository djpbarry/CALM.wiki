## Introduction
Virus Tracker is a plug-in developed for the [FIJI/ImageJ platform](http://fiji.sc) to track particles and quantify motility and fluorescence localisation. An illustration of the software's capabilities may be found in the following publication:

[Abella, J. V. G., C. Galloni, J. Pernier, D. J. Barry, S. Kjaer, M.-F. Carlier, and M. Way, 2016. Isoform diversity in the Arp2/3 complex determines actin filament dynamics. _Nat Cell Biol_ 18:76-86.](http://dx.doi.org/10.1038/ncb3286)

## User Interface
Upon selecting _CALM > Tracking > Virus Tracker_ from FIJI's _Plugins_ menu, the user is asked to select the input stacks. An interface is then presented, through which various parameters (described below) may be set:

## Detection Settings

![Detection.png](https://bitbucket.org/repo/AEKraX/images/1162709709-Detection.png)

These parameters influence the detection of virus particles in individual frames. Clicking the preview button will illustrate what particles have been detected in the current frame using the current settings.

* Detection Mode: Particles may be detected in one of three ways:
** Points - local maxima detection
** Blobs - blob detection using a Laplacian of Gaussian filter
** PSF - 2D Gaussian detector
* Spatial Resolution: the side length of one pixel in the images to be analysed.
* C1/C2 minimum Peak Size: the minimum intensity a particle must exhibit to be detected, expressed as a percentile. For example, if this value is set to 0.99, then a particle must be brighter than 99% of all the pixels in the image to be detected.
* Blob size: the approximate diameter of particles to be detected when using point or blob detection mode.
* PSF radius: the width of the Point Spread Function used to acquire the images.
* Curve fit tolerance: the minimum "goodness of fit" resulting from Gaussian-fitting that must be met for successful particle detection in the PSF detection mode.
* Pre-Process Images: if this is selected, Gaussian-filtering will be applied to the input images to suppress noise.

## Tracking Settings

![Tracking.png](https://bitbucket.org/repo/AEKraX/images/4206194220-Tracking.png)

These parameters influence the linking of detected particles into trajectories.

* Tracking model:
** Random: no assumptions are made about particle motion.
** Linear: it assumed that particle motion is approximately processive and linear.
* Frames per second: the frame rate of the input sequence.
* Minimum trajectory length: the minimum length of time a trajectory must exist to be output in the results.
* Minimum trajectory distance: the minimum distance a trajectory must traverse to be output in the results.
* Maximum linking distance: controls the maximum permissible "distance" between particles when constructing trajectories. Increase this value if large numbers of "breaks" are evident in results. Decrease this value of large "jumps" are being made in trajectory results.
* Track length: the length of the fluorescence profile extracted for each trajectory (if "Extract Fluorescence Profiles" is enabled).
* Minimum Points for MSD Calculation: minimum number of time steps that must exist to generate a point in an MSD plot.
* Colocalisation Threshold: the percentage of frames a trajectory exists for in which a significant signal must be detected in the green channel for that trajectory to be considered colocalised.
* Maximum Gap Size: the maximum size of "gaps" in trajectories, expressed in frames, that will attempted to be bridged.
* Co-Localised Only: only output those trajectories that have significant fluorescence intensities in both channels.
* Preview Results: manually select which trajectories are to be included in the output results.
* Extract Fluorescence Profiles: if selected, a series of images will be constructed for each trajectory, representing the signal in the green channel for each timepoint.
* Use Spatial Calibration: use calibration data, derived from images of fluorescent beads, when extracting fluorescence profiles.

When the *Run* button is clicked, a dialog opens for the user to specify the directory in which outputs are to be written. Once a valid directory is provided, the analysis proceeds.