## Goals

* Download the GFS Ensemble members from https://nomads.ncep.noaa.gov/pub/data/nccf/com/gens/prod/gefs.20220511/00/atmos/pgrb2ap5/. Note, it will be any file that begins with "gep" to get the individual members.
* Create a concatenated Xarray Dataset Object that has "ensemble_member" as a new dimension. Make sure to use open_mfdataset and a preprocess function.
* Demonstrate the ability to query by this new dimension.
* Create a Zarr datastore that the EDR can access.
* Add custom dimension to the GEFS collection to advertise querying by ensemble member.
* Demonstrate an EDR query that can query by this dimension.

## Notes Addressing Each Goal

## Demonstration