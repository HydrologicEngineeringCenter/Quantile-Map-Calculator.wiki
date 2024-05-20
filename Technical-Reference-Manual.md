# Overview
This project is designed to work on a batch of HEC-RAS output files. One by one, the generator reads WSE from these files, and for each cross section and grid cell in the result data the generator stores the max WSE in a histogram. Once all results have been read in, the histograms can be queried for a single, or set of quantiles, which are then written back out to a RAS file, viewable in RASMapper. The resultant profiles are WSEs which represent a statistical X% ACE. 

