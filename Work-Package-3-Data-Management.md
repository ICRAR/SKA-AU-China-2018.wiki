Deliverable - (a) An NGAS cluster is running inside SHAO cluster that manages all data - including archive, ingest cache, processing cache, and data subscriptions. (b) An IVOA compliant interface that allows users to access visibilities and images (cubes) using IVOA tools and Python API. e.g. MWA ASVO.

## Systems
* NGAS: http://159.226.233.198:7777/STATUS
* CASDA VO Tools TAP Service: http://202.127.29.97:8888/casda_vo_tools/tap

### NGAS

NGAS is used to store files and track the status of these files. The NGAS interface is only available on the SHAO network including from the cluster.

### VO Tools

The CASDA VO Tools package is used to provide a TAP service which allows access to the metadata for files in the archive.
Each file is represented by a single row in the ivoa.obscore table. The access_url column provides a link to download the file from NGAS.


## Interfaces
See the [Interfaces Page](https://github.com/ICRAR/SKA-AU-China-2018/wiki/Interfaces) for details on the interfaces between the data archive, the data transfer from Pawsey and the pipeline.

## Viewing data

To interactively access data we recommend either [Aladin](http://aladin.u-strasbg.fr/AladinDesktop/) or [TopCat](http://www.star.bris.ac.uk/~mbt/topcat/)

For automated access use the [retrieve_data_product.py](https://github.com/ICRAR/SKA-AU-China-2018/blob/master/src/datamanagement/retrieve_data_product.py) sample script to find and download a file. 

	usage: retrieve_data_product.py [-h] file_id destination_directory
	
	Check for a deposited file_id in NGAS and download it if present
	
	positional arguments:
	  file_id               The id of the data product to be checked.
	  destination_directory
	                        The directory where the resulting files will be stored
	
	optional arguments:
	  -h, --help            show this help message and exit


