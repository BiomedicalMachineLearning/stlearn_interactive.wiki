# stLearn interactive tutorial

## Step 1:

Set the path in the box as your link to 10X Visium dataset (we will try to expand to other platforms later).

![Step 1](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/step1.png)

## Step 2:

We provided 4 options for the preprocessing step.

![Step 2](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/step2.png)

## Gene plot

After run the preprocessing, the gene plot will be displayed.
- Gene: you can input any gene name that exists in the dataset.
- Spot alpha: Opacity for the spots.
- Tissue alpha: Opacity for the tissue image.
- Threshold: the gene expression threshold to be displayed. The spots with larger gene expression than the threshold will be shown.

![Gene plot](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/gene_plot.png)

## Step 3:

We combine several small steps here. First, we provided:
- Number of components to run PCA
- You can specify to use stSME or not
- Crop size image
- Radius to adjust the image for smoothing step
- Choosing the method of clustering
- Number of the neighbour for KNN

![Step 3](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/step3.png)

This step will take quite long (if you choose stSME method). You can track the progress in the command line screen.

![stSME1](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/extraction.png)

![stSME2](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/extraction_done.png)

It also generates the initial result of Pseudotime analysis (PAGA method).

![PT result](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/PT.png)

## Step 4:

We provided 3 components of the Pseudotimespace analysis in this step.

The first one is the mapping of the pseudotimespace value in the Spatial Transcriptomics tissue.

Parameters:
- Specify the root cluster
- Spot index as the root spot
- Eps parameter for the localization process
- You can choose which clusters should be displayed
- Spot alpha and tissue alpha are the opacity options.

![PTS result_1](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/PTS_1.png)

The second component is the local analysis for PTS.

Parameters:
- Choose which cluster to run the analysis. This cluster has to be more than one sub-clusters (spatially distributed).
- You can choose the weight to balance between gene expression and spatial relationship.
- Inverse or reverse the pseudotimespace value.
- Spot alpha and tissue alpha are the opacity option.

![PTS local](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/PTS_local.png)

The final component is the global analysis for PTS.

Parameters:
- Choose a set of clusters to run the global analysis. With this current algorithm, we recommend choosing a pair of clusters.
- You can choose the weight to balance between gene expression and spatial relationship.
- Spot alpha and tissue alpha are the opacity option.

![PTS global](https://github.com/BiomedicalMachineLearning/stlearn_interactive/blob/master/img/PTS_global.png)