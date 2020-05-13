## Run 
<p align="center"><img src="https://github.com/thomasdenecker/START-R/blob/master/docs/Images/wiki/h.png" alt="Step h" width="100%"></p>

The user just has to click on the “Run” button to launch the analysis. 

## Processing
<p align="center"><img src="https://github.com/thomasdenecker/START-R/blob/master/docs/Images/wiki/i.png" alt="Step h" width="100%"></p>

The analysis will be processed in around 15 minutes. 

## Performed
<p align="center"><img src="https://github.com/thomasdenecker/START-R/blob/master/docs/Images/wiki/j.png" alt="Step h" width="100%"></p>

A green check mark will appear on the screen when the analysis is performed. When an analysis is done with START-R analyzer, all results for this analysis are available in the folder START-R_analyzer/Outputs. The folder name begins with the date of analysis and successive numbers (the first analysis will be named 20200511_1, the second analysis 20200511_2 …). A summary of the analysis can be found in the codebook.txt file. This software offers several types of outputs to evaluate the results. Text outputs are in bed format. The BED format consists of one line per feature, each containing 3-12 columns of data, plus optional track definition lines. The first three fields in each feature line are required: chrom (name of the chromosome or scaffold), chromStart and chromEnd (start and end position of the feature in standard chromosomal coordinates). With bed files outputs, START-R results can be integrated in Galaxy workflow to perform further analyses. Galaxy is an open source web-based platform for data intensive biomedical research.