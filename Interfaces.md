Overview of relevant interfaces - see separate work package areas for details.

There was discussion on how to version the interfaces to ensure compliance and compatibility and we decided that for such a short time frame the overhead of a formal system for a small number of interfaces was not worth the effort. Instead, here we will document the essentials of the interfaces and the dependencies between them.

It is important that _any_ changes to the interfaces are documented here _before_ they are deployed and dependent teams are informed of the changes.

# Data Transfer
**dependent on: None** | **has dependents: integration**

* There will be an archive_event trigger (currently a WIP) in the SHAO NGAS server which will, once all files for an observation have arrived, trigger the ASKAP or MWA pipelines. Specifically it will execute the appropriate bash script and pass the observation identifier as well as the list of files that the observation needs.

# Data Management
NEEDS_WORK

**dependent on: data transfer** | **has dependents: integration**

**List available files**

`wget -O /dev/stdout 'http://159.226.233.198:7777/QUERY?query=files_list&format=list'`

**Trigger processing**

See [ngas plugins](https://github.com/ICRAR/SKA-AU-China-2018/tree/master/src/datamanagement/ngas-plugins)

Source extractor `src/datamanagement/ngas-plugins/kickoff_source_extractor.py` to call `src/integration/test-source-finding/test1-export-graph.py`

**Catalogue Access**

TopCat access TAP server at <http://202.127.29.97:8888/casda_vo_tools/tap>

# Pipelines
**dependent on: data management** | **has dependents: integration**

See [Pipeline-Interfaces.txt](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/pipelines/Pipeline-Interfaces.txt)

**Trigger pipeline**

`python trigger_pipeline.py --imglist singleSource.fits --parset selavy-singleSource.in`

Will initiate the pipeline and load the data referenced by `imglist` from local disk.

This will need to be integrated to use NGAS (TODO)

**Retrieve from NGAS**

`ngas-get-files.py`

**Archive Product**

The pipeline will store `selavy-results.components.xml` in NGAS. Content type `Content-Type: application/VOTABLE`.

# Hardware/Software co-design
TODO

**dependent on:** | **has dependents:**

**Monitoring Execution**