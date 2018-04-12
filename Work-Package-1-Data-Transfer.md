Deliverable - MWA and ASKAP datasets are being transferred from Pawsey to SHAO in a streaming mode with user-friendly management consoles at a sustained rate of >400 MB/s.

# Network testing and troubleshooting 
## MWA
* iperf
* obsdownload
* Actions: set optimised kernel parameters for TCP window size, etc

## ASKAP
* iperf
* obsdownload
* Actions: set optimised kernel parameters for TCP window size, etc (WIP)

# MWA NGAS subscription to SHAO:
`curl "http://fe2.pawsey.org.au:7777/SUBSCRIBE?priority=1&url=http://159.226.233.198:7777/ARCHIVE&subscr_id=fe02_to_shao&filter_plug_in=ngamsMWA_SHAO_FilterPlugin&start_date=2013-01-01T12:00:00.000&concurrent_threads=12" --user x:x`

[Data-Transfer-performance-results](Data-Transfer-performance-results)