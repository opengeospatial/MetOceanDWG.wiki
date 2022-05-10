### POST Testing Between the following implementations:

* http://data-api-c.mdl.nws.noaa.gov/OGC-EDR-API
* http://labs.metoffice.gov.uk/edr

### What to test
* Thredds based GFS collections
* X-www-form-urlencoded


### Isobaric Collection

**NWS - gfs_025_time3-isobaric1-lat-lon**

_Time Series Position Query_



_Time Series Area Query_



**UK Met Office - gfs-isobaric_data**


_Time Series Position Query_



_Time Series Area Query_


### NWS Implementation Fixes During Testing
* Appears to be a coordinate issue with x for the NWS implementation of Thredds Fixed
* Appears that NWS implementation can’t query for a single time for Thredds
* NWS implementation is not sending back “application/json” in response header for Thredds
