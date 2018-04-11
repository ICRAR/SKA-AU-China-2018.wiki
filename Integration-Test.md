# Objective
The objective is to load and process data and to verify that pipeline processing products are as expected. The [processing data flow picture](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/files/common/images/SHAO%20Workshop%20Data%20Flow.png) shows a flow of data from Pawsey to the local NGAS server at Shanghai. The arrival of this data triggers loading and processing of the data to perform imaging and source finding tasks (depending on use case) and the generation of data products. These products are stored in the archive and made available via CASDA VO Tools.

# Approach

Load data and process - 
* in the first instance this can be a file currently stored in local NGAS instance
* preference is to have the completion of data transfer from Pawsey to local NGAS trigger processing (this has now been dropped due to the need to change production code at Pawsey) 
* processing completes and archives data products 
* examine data products
* test succeeds if data products as expected, otherwise fails

# Use cases
Listed in order or priority

## Source Finding
Initial target is to perform a source finding operation (see [pipelines functional test notes](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/Simple-integration-test.txt)).

Input -
* a 512x512 pixel image with a single component at the centre, [src/pipelines/singleSource.fits](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/singleSource.fits)
* parset for configuration, [src/pipelines/Simple_Selavy_Test/selavy-singleSource.in](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-singleSource.in)

Output -
* components catalogue - text format
* components catalogue - xml/VO format
* island results also generated (not planning to use)

Expected result -
* components catalogue - text format, [src/pipelines/Simple_Selavy_Test/selavy-results.components.txt](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-results.components.txt)
* components catalogue - xml/VO format, [src/pipelines/Simple_Selavy_Test/selavy-results.components.xml](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-results.components.xml)

Pass when -
The RA/Dec and flux values (flux_peak, flux_int) in the output files are the same as those in the expected result files (above).

## Continuum Image ASKAP

## Continuum Image MWA

## Spectral Line MWA