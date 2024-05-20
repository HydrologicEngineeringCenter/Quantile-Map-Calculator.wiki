# Overview
This project is designed to work on a batch of HEC-RAS output files. One by one, the generator reads WSE from these files, and for each cross section and grid cell in the result data the generator stores the max WSE in a histogram. Once all results have been read in, the histograms can be queried for a single, or set of quantiles, which are then written back out to a RAS file, viewable in RASMapper. The resultant profiles are WSEs which represent a statistical X% ACE. 

# Conceptual Compute
Assume we have the HEC-RAS output files for multiple realizations of an HEC-WAT Compute. Realizations of 500 events each. 100 realizations. 

For each realization we will loop through the RAS output files, extracting the maximum WSEs into Histograms. Once we have all the wses recorded, we can query each individual histogram by exceedance probability, and record that set of values as the X% ACE profile for that realization. The result of each realization will be written out as a hijacked RAS output file.

Once we have the quantiles saved for the 100 realizations, we'll run the analysis again, using the same strategy, but with the new quantile profiles as the source. The histograms from this loop will represent for each quantile event, the likelihood of wse. From here we can compute new quantiles that would represent the confidence of that AEP in the vertical direction. 



 

   