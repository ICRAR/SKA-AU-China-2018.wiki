# Objective
The objective is to load and process data and to verify that pipeline processing products are as expected. The [processing data flow picture](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/files/common/images/SHAO%20Workshop%20Data%20Flow.png) shows a flow of data from Pawsey to the local NGAS server at Shanghai. The arrival of this data triggers loading and processing of the data to perform imaging and source finding tasks (depending on use case) and the generation of data products. These products are stored in the archive and made available via CASDA VO Tools.

# Approach
In the first instance we will process a file currently stored in local NGAS instance.

The preference is to have the completion of data transfer from Pawsey to local NGAS trigger processing.

**Transfer data from Pawsey to SHAO NGAS**

* once file transfers are complete 'event' is fired to run NGAS plugin [`src/datamanagement/ngas-plugins/kickoff_source_extractor.py`](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/datamanagement/ngas-plugins/kickoff_source_extractor.py)
* this calls the wrapper [`<test>_export_script.py`](https://github.com/ICRAR/SKA-AU-China-2018/tree/master/src/integration/code) to initiate **load data and process**.

**Load data and process**

* extract nominated file(s) from NGAS
* initialise env
* call processing task and [`wait_for_file`](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/integration/code/integration_common/wait_for_file_drop.py) result data product(s)
* processing completes - archives data products to NGAS

**Verification**

* examine data products via _topcat_
* test succeeds if data products as expected, otherwise fails

# Use cases
Listed in order of priority

## Source Finding
Initial target is to perform a source finding operation (see [pipelines functional test notes](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/Simple-integration-test.txt)).

**Input**
* a 512x512 pixel image with a single component at the centre, [src/pipelines/singleSource.fits](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/singleSource.fits)
* parset for configuration, [src/pipelines/Simple_Selavy_Test/selavy-singleSource.in](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-singleSource.in)

**Output**
* components catalogue - text format
* components catalogue - xml/VO format
* island results also generated (not planning to use)

**Expected result**
* components catalogue - text format, [src/pipelines/Simple_Selavy_Test/selavy-results.components.txt](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-results.components.txt)
* components catalogue - xml/VO format, [src/pipelines/Simple_Selavy_Test/selavy-results.components.xml](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Simple_Selavy_Test/selavy-results.components.xml)

**Pass when**
The RA/Dec and flux values (flux_peak, flux_int) in the output files are the same as those in the expected result files (above).

## Continuum Image ASKAP

## Continuum Image MWA

## Spectral Line MWA