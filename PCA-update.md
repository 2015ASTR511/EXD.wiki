Moved Zeljko's initial python code to two notebooks.

In apogee_pca I've started doing PCA on the 15 abundances. Ideally, we'll be able to describe the alpha element abundances with just a few components, instead of using all 15 measurements. Some of the figures show large scatter plots where I'm plotting given eigen coefficients against each other, looking for correlations. The money plot of today will look something like [this](http://www.astroml.org/book_figures/chapter7/fig_spec_reconstruction.html) where our x-axis will be the 15 different abundances (think of it as a really, really low-resolution spectrum we're trying to reconstruct).

**What has NOT been done is flag checking!** Let's put people on this...