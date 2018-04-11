# Objective
The objective is to verify that pipeline processing products are as expected. The [processing data flow picture](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/files/common/images/SHAO%20Workshop%20Data%20Flow.png) shows a flow of data from Pawsey to the local NGAS server at Shanghai. The arrival of this data triggers loading and processing of the data to perform imaging and source finding tasks (depending on use case) and the generation of data products. These products are stored in the archive and made available via CASDA VO Tools.

# Approach
Initial target is to perform a source finding operation.

Load data and process - 
* in the first instance this can be a file currently stored in local NGAS instance
* preference is to have the completion of data transfer from Pawsey to local NGAS trigger processing
* processing completes and archives data products 
* examine data products
* test succeeds if data products as expected, otherwise fails

# Use cases
Listed in order or priority

## Source Finding
Input -
* image file with bright single source, [singleSource.fits](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/singleSource.fits)

## Continuum Image ASKAP

## Continuum Image MWA

## Spectral Line MWA