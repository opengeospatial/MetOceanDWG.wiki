## Background

* In relation to the following EDR SWG issue: https://github.com/opengeospatial/ogcapi-environmental-data-retrieval/issues/338

## Goals

* Download the GFS Ensemble members from https://nomads.ncep.noaa.gov/pub/data/nccf/com/gens/prod/gefs.20220511/00/atmos/pgrb2ap5/. Note, it will be any file that begins with "gep" to get the individual members.
* Create a concatenated Xarray Dataset Object that has "ensemble_member" as a new dimension. Make sure to use open_mfdataset and a preprocess function.
* Create a Zarr datastore that the EDR can access.
* Add custom dimension to the GEFS collection to advertise querying by ensemble member.
* Demonstrate an EDR query that can query by this dimension.

## Notes Addressing Each Goal

### Download of GFS Ensemble Members

* Straightforward to download all of the members to a directory.

```python
def multi_process_loop(model,model_run,file_location):
   hour_list=list()
   os.makedirs(file_location+'/data_download')
   this_day=date.today().isoformat().replace('-','')
   if 'gfs' in model:
      url='https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.'+this_day+'/'+model_run+'/atmos/'
   if 'gefs' in model:
      url='https://nomads.ncep.noaa.gov/pub/data/nccf/com/gens/prod/gefs.'+this_day+'/'+model_run+'/atmos/pgrb2ap5/'
   file_list=[]
   print('requesting '+url)
   rq=requests.get(url)
   print('request successful')
   html=rq.text
   soup=BeautifulSoup(html,'html.parser')
   for hr in soup.find_all('a'):
      file_text=hr.text
      if 'gfs.t'+model_run+'z.pgrb2.1p00' in hr.text and '.idx' not in hr.text and '.anl' not in hr.text:
         url_get=url+hr.text
         file_list.append(url_get)
      if 'gefs' in model and 'avg' in model:
         if 'geavg.t'+model_run+'z.pgrb2a.0p50' in hr.text and '.idx' not in hr.text and '.anl' not in hr.text:
            url_get=url+hr.text
            file_list.append(url_get)
      if 'gefs' in model and 'mem' in model:
         if 'gep' in hr.text and model_run+'z.pgrb2a.0p50' in hr.text and '.idx' not in hr.text and '.anl' not in hr.text:
            url_get=url+hr.text
            file_list.append(url_get)
   pool=Pool()
   pool.map(sys_request,file_list)
   return
```

* The python script takes in arguments like this: ./download_model_data.py gefsmem_050 00 /data (first arg= model argument, second arg= model run, third arg = output directory).
* Based on these arguments, a list of URL's is formulated to download.


```python
def sys_request(i):
   try:
      file_name=i.split('/')[-1]
      urllib.request.urlretrieve(i,file_location+'/data_download/'+file_name)
      print(file_name + ' downloaded')
   except:
      pass
   return
```
* Given the URL list, python multiprocessing is used to download to the specified directory.


### Concatenated Xarray Dataset Using open_mfdataset with ensemble_member added as a dimension

```python
def create_collections_mem(download_grib_location,zarr_output_location,model):
   client=Client(n_workers=10)
   ds=xr.open_mfdataset(download_grib_location+'/data_download/*',engine='pynio',preprocess=set_mem_dim,compat='override',coords='all')
   import pdb; pdb.set_trace()
   collection_dict={}
   return

def set_mem_dim(ds):
   ensemble_member=ds.encoding['source'].split('/')[-1].split('.')[0]
   ds=ds.assign_coords({'ensemble_member': ensemble_member})
   ds=ds.expand_dims('ensemble_member')
   return ds
```

* Above, you can see that we access the directory containing the downloaded GRIB files for each ensemble member. 
* We use the set_mem_dim function to find the ensemble_member from the source file name. 
* We then assign a coordinate to be ensemble_member and expand the Xarray dataset dimensions to match this.
* At the point of import pdb; we end up with a concatenated Xarray dataset containing all of the ensemble members.

```
(Pdb) ds
<xarray.Dataset>
Dimensions:                   (ensemble_member: 24, lat_0: 361, lon_0: 720, lv_ISBL0: 10, lv_
Coordinates:
  * ensemble_member           (ensemble_member) <U5 'gep01' 'gep02' ... 'gep30'
  * lv_ISBL2                  (lv_ISBL2) float32 1e+03 5e+03 ... 9.25e+04 1e+05
  * lv_ISBL1                  (lv_ISBL1) float32 1e+03 5e+03 ... 9.25e+04 1e+05
  * lat_0                     (lat_0) float32 90.0 89.5 89.0 ... -89.5 -90.0
  * lon_0                     (lon_0) float32 0.0 0.5 1.0 ... 358.5 359.0 359.5
  * lv_ISBL0                  (lv_ISBL0) float32 1e+03 5e+03 ... 9.25e+04 1e+05
Data variables: (12/66)
    TMP_P1_L100_GLL0          (ensemble_member, lv_ISBL0, lat_0, lon_0) float32 dask.array<ch
    TMP_P1_L103_GLL0          (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    RH_P1_L100_GLL0           (ensemble_member, lv_ISBL0, lat_0, lon_0) float32 dask.array<ch
    RH_P1_L103_GLL0           (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    PWAT_P1_L200_GLL0         (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    SNOD_P1_L1_GLL0           (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    ...                        ...
    USWRF_P11_L1_GLL0_avg6h   (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    DLWRF_P11_L1_GLL0_avg6h   (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    ULWRF_P11_L1_GLL0_avg6h   (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    ULWRF_P11_L8_GLL0_avg6h   (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    TCDC_P11_L10_GLL0_avg6h   (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(1
    HGT_P1_L1_GLL0            (ensemble_member, lat_0, lon_0) float32 dask.array<chunksize=(7
```
* Above is the Xarray Dataset Object in its entirety.

```
(Pdb) ds['TMP_P1_L100_GLL0']
<xarray.DataArray 'TMP_P1_L100_GLL0' (ensemble_member: 24, lv_ISBL0: 10, lat_0: 361, lon_0: 7
dask.array<where, shape=(24, 10, 361, 720), dtype=float32, chunksize=(16, 10, 361, 720), chun
Coordinates:
  * ensemble_member  (ensemble_member) <U5 'gep01' 'gep02' ... 'gep29' 'gep30'
  * lat_0            (lat_0) float32 90.0 89.5 89.0 88.5 ... -89.0 -89.5 -90.0
  * lon_0            (lon_0) float32 0.0 0.5 1.0 1.5 ... 358.0 358.5 359.0 359.5
  * lv_ISBL0         (lv_ISBL0) float32 1e+03 5e+03 1e+04 ... 9.25e+04 1e+05
Attributes:
    center:                                         US National Weather Servi...
    production_status:                              Operational products
    long_name:                                      Temperature
    units:                                          K
    grid_type:                                      Latitude/longitude
    parameter_discipline_and_category:              Meteorological products, ...
    parameter_template_discipline_category_number:  [1 0 0 0]
    level_type:                                     Isobaric surface (Pa)
    forecast_time:                                  [6]
    forecast_time_units:                            hours
    initial_time:                                   05/11/2022 (00:00)
```
* Above, we drill into a specific weather variable

```
(Pdb) ds.ensemble_member
<xarray.DataArray 'ensemble_member' (ensemble_member: 24)>
array(['gep01', 'gep02', 'gep03', 'gep04', 'gep05', 'gep06', 'gep07', 'gep08',
       'gep09', 'gep10', 'gep11', 'gep12', 'gep18', 'gep20', 'gep21', 'gep22',
       'gep23', 'gep24', 'gep25', 'gep26', 'gep27', 'gep28', 'gep29', 'gep30'],
      dtype='<U5')
Coordinates:
  * ensemble_member  (ensemble_member) <U5 'gep01' 'gep02' ... 'gep29' 'gep30'
```
* Above, we see the individual ensemble members as coordinates/dimensions

### Create a Zarr Datastore

* I should note that the NWS has a practice of creating collections of data that are weather parameters that match dimensionality.
* There is code that organizes the xarray datasets in that way. Once that logic is in place, we convert to zarr using the .to_zarr function of Xarray.

Below is a demonstration of the resulting Zarr datastores and one of the datastores being opened using Xarray's open_zarr function:

```
(env) [shane.mill@ip-205-156-8-70 2022-05-11T00:00:00]$ cd zarr
(env) [shane.mill@ip-205-156-8-70 zarr]$ ls
gefsmem_050_ensemble_member_lat_0_lon_0_depth_below_land_surface_m_2L106
gefsmem_050_ensemble_member_lat_0_lon_0_entire_atmosphere_considered_as_a_single_layer_L200
gefsmem_050_ensemble_member_lat_0_lon_0_entire_atmosphere_L10
gefsmem_050_ensemble_member_lat_0_lon_0_ground_or_water_surface_L1
gefsmem_050_ensemble_member_lat_0_lon_0_isobaric_surface_pa_L100
gefsmem_050_ensemble_member_lat_0_lon_0_level_at_specified_pressure_difference_from_ground_to_level_pa_2L108
gefsmem_050_ensemble_member_lat_0_lon_0_mean_sea_level_pa_L101
gefsmem_050_ensemble_member_lat_0_lon_0_nominal_top_of_the_atmosphere_L8
gefsmem_050_ensemble_member_lat_0_lon_0_specified_height_level_above_ground_m_L103
gefsmem_050_ensemble_member_lv_ISBL0_lat_0_lon_0_isobaric_surface_pa
gefsmem_050_ensemble_member_lv_ISBL1_lat_0_lon_0_isobaric_surface_pa
gefsmem_050_ensemble_member_lv_ISBL2_lat_0_lon_0_isobaric_surface_pa
(env) [shane.mill@ip-205-156-8-70 zarr]$ python
Python 3.7.11 (default, Jul 27 2021, 14:32:16)
[GCC 7.5.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import xarray as xr
>>> ds=xr.open_zarr('gefsmem_050_ensemble_member_lv_ISBL0_lat_0_lon_0_isobaric_surface_pa')
>>> ds
<xarray.Dataset>
Dimensions:           (ensemble_member: 24, lat_0: 361, lon_0: 720, lv_ISBL0: 10)
Coordinates:
  * ensemble_member   (ensemble_member) <U5 'gep01' 'gep02' ... 'gep29' 'gep30'
  * lat_0             (lat_0) float32 90.0 89.5 89.0 88.5 ... -89.0 -89.5 -90.0
  * lon_0             (lon_0) float32 0.0 0.5 1.0 1.5 ... 358.5 359.0 359.5
  * lv_ISBL0          (lv_ISBL0) float32 1e+03 5e+03 1e+04 ... 9.25e+04 1e+05
Data variables:
    RH_P1_L100_GLL0   (ensemble_member, lv_ISBL0, lat_0, lon_0) float32 dask.array<chunksize=(12, 10, 361, 720), meta=np.ndarray>
    TMP_P1_L100_GLL0  (ensemble_member, lv_ISBL0, lat_0, lon_0) float32 dask.array<chunksize=(12, 10, 361, 720), meta=np.ndarray>
```
* Above you can see the resulting Zarr datastore opened as an xarray dataset object with the ensemble_member dimension in place.

## Hurdle

* In introducing the forecast times, I am finding that there is so much data that it is difficult to process and chunk on my system. Working through that now.

* I found a potential solution that will create a template for your Zarr store, and then you can fill your Zarr store without loading it while appending: https://discourse.pangeo.io/t/processing-large-too-large-for-memory-xarray-datasets-and-writing-to-netcdf/1724/7. I haven't been able to successfully implement this yet.


## Demonstration

* Managed to get a collection called 
* Collection Metadata looks like:

```json
{
   "links":[
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00?f=application%2Fjson",
         "rel":"self",
         "type":"application/json",
         "title":"2022-05-12T00:00:00 document as json"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/position",
         "rel":"self",
         "type":"position",
         "title":"Position Query",
         "self":"Position"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/area",
         "rel":"self",
         "type":"area",
         "title":"Area Query",
         "self":"Area"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/radius",
         "rel":"self",
         "type":"radius",
         "title":"Radius Query",
         "self":"Radius"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/cube",
         "rel":"self",
         "type":"cube",
         "title":"Cube Query",
         "self":"Cube"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/trajectory",
         "rel":"self",
         "type":"trajectory",
         "title":"Trajectory Query",
         "self":"Trajectory"
      },
      {
         "href":"http://localhost:5400/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1/instances/2022-05-12T00:00:00/corridor",
         "rel":"self",
         "type":"corridor",
         "title":"Corridor Query",
         "self":"Corridor"
      }
   ],
   "title":"automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1",
   "id":"automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1",
   "keywords":[
      
   ],
   "extent":{
      "spatial":{
         "bbox":[
            0.0,
            90.0,
            359.5,
            -90.0
         ],
         "crs":[
            {
               "id":"EPSG:4326",
               "wkt":"GEOGCS['unknown',DATUM['WGS_1984',SPHEROID['WGS 84',6378137,298.257223563,AUTHORITY['EPSG','7030']],AUTHORITY['EPSG','6326']],PRIMEM['Greenwich',0,AUTHORITY['EPSG','8901']],UNIT['degree',0.0174532925199433,AUTHORITY['EPSG','9122']],AXIS['Longitude',EAST],AXIS['Latitude',NORTH]]"
            }
         ]
      },
      "temporal":{
         "interval":[
            [
               "2022-05-12T00:00:00Z",
               "2022-05-12T00:00:00Z"
            ]
         ],
         "trs":"http://www.opengis.net/def/uom/ISO-8601/0/Gregorian",
         "values":[
            "2022-05-12T00:00:00Z"
         ]
      },
      "vertical":{
         "interval":[
            [
               "0.0",
               "0.0"
            ]
         ],
         "vrs":"VERTCS['WGS_1984',DATUM['D_WGS_1984',SPHEROID['WGS_1984',6378137.0,298.257223563]],PARAMETER['lv_0',0.0],PARAMETER['Direction',1.0],UNIT['undefined',1.0]],AXIS['Up',UP]",
         "values":[
            "0.0"
         ]
      },
      "custom":[
         {
            "id":"ensemble_member",
            "interval":[
               [
                  1,
                  22
               ]
            ],
            "values":[
               1,
               2,
               3,
               4,
               5,
               6,
               7,
               8,
               9,
               10,
               11,
               12,
               13,
               14,
               15,
               16,
               17,
               18,
               19,
               20,
               21,
               22
            ],
            "reference":""
         }
      ]
   },
   "parameter_names":{
      "APCP_P11_L1_GLL0_acc":{
         "Type":"Parameter",
         "id":"APCP_P11_L1_GLL0_acc",
         "description":"Total precipitation",
         "unit":{
            "label":"kg m-2",
            "symbol":{
               "value":"kg m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"APCP_P11_L1_GLL0_acc",
            "label":"Total precipitation"
         }
      },
      "APCP_P11_L1_GLL0_acc3h":{
         "Type":"Parameter",
         "id":"APCP_P11_L1_GLL0_acc3h",
         "description":"Total precipitation",
         "unit":{
            "label":"kg m-2",
            "symbol":{
               "value":"kg m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"APCP_P11_L1_GLL0_acc3h",
            "label":"Total precipitation"
         }
      },
      "APCP_P11_L1_GLL0_acc6h":{
         "Type":"Parameter",
         "id":"APCP_P11_L1_GLL0_acc6h",
         "description":"Total precipitation",
         "unit":{
            "label":"kg m-2",
            "symbol":{
               "value":"kg m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"APCP_P11_L1_GLL0_acc6h",
            "label":"Total precipitation"
         }
      },
      "CFRZR_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"CFRZR_P11_L1_GLL0_avg",
         "description":"Categorical freezing rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CFRZR_P11_L1_GLL0_avg",
            "label":"Categorical freezing rain (yes=1; no=0)"
         }
      },
      "CFRZR_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"CFRZR_P11_L1_GLL0_avg3h",
         "description":"Categorical freezing rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CFRZR_P11_L1_GLL0_avg3h",
            "label":"Categorical freezing rain (yes=1; no=0)"
         }
      },
      "CFRZR_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"CFRZR_P11_L1_GLL0_avg6h",
         "description":"Categorical freezing rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CFRZR_P11_L1_GLL0_avg6h",
            "label":"Categorical freezing rain (yes=1; no=0)"
         }
      },
      "CICEP_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"CICEP_P11_L1_GLL0_avg",
         "description":"Categorical ice pellets (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CICEP_P11_L1_GLL0_avg",
            "label":"Categorical ice pellets (yes=1; no=0)"
         }
      },
      "CICEP_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"CICEP_P11_L1_GLL0_avg3h",
         "description":"Categorical ice pellets (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CICEP_P11_L1_GLL0_avg3h",
            "label":"Categorical ice pellets (yes=1; no=0)"
         }
      },
      "CICEP_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"CICEP_P11_L1_GLL0_avg6h",
         "description":"Categorical ice pellets (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CICEP_P11_L1_GLL0_avg6h",
            "label":"Categorical ice pellets (yes=1; no=0)"
         }
      },
      "CRAIN_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"CRAIN_P11_L1_GLL0_avg",
         "description":"Categorical rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CRAIN_P11_L1_GLL0_avg",
            "label":"Categorical rain (yes=1; no=0)"
         }
      },
      "CRAIN_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"CRAIN_P11_L1_GLL0_avg3h",
         "description":"Categorical rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CRAIN_P11_L1_GLL0_avg3h",
            "label":"Categorical rain (yes=1; no=0)"
         }
      },
      "CRAIN_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"CRAIN_P11_L1_GLL0_avg6h",
         "description":"Categorical rain (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CRAIN_P11_L1_GLL0_avg6h",
            "label":"Categorical rain (yes=1; no=0)"
         }
      },
      "CSNOW_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"CSNOW_P11_L1_GLL0_avg",
         "description":"Categorical snow (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CSNOW_P11_L1_GLL0_avg",
            "label":"Categorical snow (yes=1; no=0)"
         }
      },
      "CSNOW_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"CSNOW_P11_L1_GLL0_avg3h",
         "description":"Categorical snow (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CSNOW_P11_L1_GLL0_avg3h",
            "label":"Categorical snow (yes=1; no=0)"
         }
      },
      "CSNOW_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"CSNOW_P11_L1_GLL0_avg6h",
         "description":"Categorical snow (yes=1; no=0)",
         "unit":{
            "label":"non-dim",
            "symbol":{
               "value":"non-dim",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"CSNOW_P11_L1_GLL0_avg6h",
            "label":"Categorical snow (yes=1; no=0)"
         }
      },
      "DLWRF_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"DLWRF_P11_L1_GLL0_avg",
         "description":"Downward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DLWRF_P11_L1_GLL0_avg",
            "label":"Downward long-wave radiation flux"
         }
      },
      "DLWRF_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"DLWRF_P11_L1_GLL0_avg3h",
         "description":"Downward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DLWRF_P11_L1_GLL0_avg3h",
            "label":"Downward long-wave radiation flux"
         }
      },
      "DLWRF_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"DLWRF_P11_L1_GLL0_avg6h",
         "description":"Downward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DLWRF_P11_L1_GLL0_avg6h",
            "label":"Downward long-wave radiation flux"
         }
      },
      "DSWRF_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"DSWRF_P11_L1_GLL0_avg",
         "description":"Downward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DSWRF_P11_L1_GLL0_avg",
            "label":"Downward short-wave radiation flux"
         }
      },
      "DSWRF_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"DSWRF_P11_L1_GLL0_avg3h",
         "description":"Downward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DSWRF_P11_L1_GLL0_avg3h",
            "label":"Downward short-wave radiation flux"
         }
      },
      "DSWRF_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"DSWRF_P11_L1_GLL0_avg6h",
         "description":"Downward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"DSWRF_P11_L1_GLL0_avg6h",
            "label":"Downward short-wave radiation flux"
         }
      },
      "HGT_P1_L1_GLL0":{
         "Type":"Parameter",
         "id":"HGT_P1_L1_GLL0",
         "description":"Geopotential height",
         "unit":{
            "label":"gpm",
            "symbol":{
               "value":"gpm",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"HGT_P1_L1_GLL0",
            "label":"Geopotential height"
         }
      },
      "ICETK_P1_L1_GLL0":{
         "Type":"Parameter",
         "id":"ICETK_P1_L1_GLL0",
         "description":"Ice thickness",
         "unit":{
            "label":"m",
            "symbol":{
               "value":"m",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"ICETK_P1_L1_GLL0",
            "label":"Ice thickness"
         }
      },
      "LHTFL_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"LHTFL_P11_L1_GLL0_avg",
         "description":"Latent heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"LHTFL_P11_L1_GLL0_avg",
            "label":"Latent heat net flux"
         }
      },
      "LHTFL_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"LHTFL_P11_L1_GLL0_avg3h",
         "description":"Latent heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"LHTFL_P11_L1_GLL0_avg3h",
            "label":"Latent heat net flux"
         }
      },
      "LHTFL_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"LHTFL_P11_L1_GLL0_avg6h",
         "description":"Latent heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"LHTFL_P11_L1_GLL0_avg6h",
            "label":"Latent heat net flux"
         }
      },
      "PRES_P1_L1_GLL0":{
         "Type":"Parameter",
         "id":"PRES_P1_L1_GLL0",
         "description":"Pressure",
         "unit":{
            "label":"Pa",
            "symbol":{
               "value":"Pa",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"PRES_P1_L1_GLL0",
            "label":"Pressure"
         }
      },
      "SHTFL_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"SHTFL_P11_L1_GLL0_avg",
         "description":"Sensible heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"SHTFL_P11_L1_GLL0_avg",
            "label":"Sensible heat net flux"
         }
      },
      "SHTFL_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"SHTFL_P11_L1_GLL0_avg3h",
         "description":"Sensible heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"SHTFL_P11_L1_GLL0_avg3h",
            "label":"Sensible heat net flux"
         }
      },
      "SHTFL_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"SHTFL_P11_L1_GLL0_avg6h",
         "description":"Sensible heat net flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"SHTFL_P11_L1_GLL0_avg6h",
            "label":"Sensible heat net flux"
         }
      },
      "SNOD_P1_L1_GLL0":{
         "Type":"Parameter",
         "id":"SNOD_P1_L1_GLL0",
         "description":"Snow depth",
         "unit":{
            "label":"m",
            "symbol":{
               "value":"m",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"SNOD_P1_L1_GLL0",
            "label":"Snow depth"
         }
      },
      "ULWRF_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"ULWRF_P11_L1_GLL0_avg",
         "description":"Upward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"ULWRF_P11_L1_GLL0_avg",
            "label":"Upward long-wave radiation flux"
         }
      },
      "ULWRF_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"ULWRF_P11_L1_GLL0_avg3h",
         "description":"Upward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"ULWRF_P11_L1_GLL0_avg3h",
            "label":"Upward long-wave radiation flux"
         }
      },
      "ULWRF_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"ULWRF_P11_L1_GLL0_avg6h",
         "description":"Upward long-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"ULWRF_P11_L1_GLL0_avg6h",
            "label":"Upward long-wave radiation flux"
         }
      },
      "USWRF_P11_L1_GLL0_avg":{
         "Type":"Parameter",
         "id":"USWRF_P11_L1_GLL0_avg",
         "description":"Upward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"USWRF_P11_L1_GLL0_avg",
            "label":"Upward short-wave radiation flux"
         }
      },
      "USWRF_P11_L1_GLL0_avg3h":{
         "Type":"Parameter",
         "id":"USWRF_P11_L1_GLL0_avg3h",
         "description":"Upward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"USWRF_P11_L1_GLL0_avg3h",
            "label":"Upward short-wave radiation flux"
         }
      },
      "USWRF_P11_L1_GLL0_avg6h":{
         "Type":"Parameter",
         "id":"USWRF_P11_L1_GLL0_avg6h",
         "description":"Upward short-wave radiation flux",
         "unit":{
            "label":"W m-2",
            "symbol":{
               "value":"W m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"USWRF_P11_L1_GLL0_avg6h",
            "label":"Upward short-wave radiation flux"
         }
      },
      "WEASD_P1_L1_GLL0":{
         "Type":"Parameter",
         "id":"WEASD_P1_L1_GLL0",
         "description":"Water equivalent of accumulated snow depth",
         "unit":{
            "label":"kg m-2",
            "symbol":{
               "value":"kg m-2",
               "type":"http://www.opengis.net/def/uom/UCUM/"
            }
         },
         "observedProperty":{
            "id":"WEASD_P1_L1_GLL0",
            "label":"Water equivalent of accumulated snow depth"
         }
      }
   },
   "data_queries":{
      "position":{
         "title":"Position Query",
         "description":"Query to return wkt for position",
         "query_type":"position",
         "output_formats":[
            "CoverageJSON"
         ],
         "default_output_format":[
            "CoverageJSON"
         ]
      },
      "radius":{
         "title":"Radius Query",
         "description":"Query to return wkt for radius",
         "query_type":"radius",
         "output_formats":[
            "CoverageJSON",
            "GRIB",
            "NetCDF",
            "COGeotiff"
         ],
         "default_output_format":"CoverageJSON"
      },
      "area":{
         "title":"Area Query",
         "description":"Query to return wkt for area",
         "query_type":"area",
         "output_formats":[
            "CoverageJSON",
            "GRIB",
            "NetCDF",
            "COGeotiff"
         ],
         "default_output_format":"CoverageJSON"
      },
      "cube":{
         "title":"Cube Query",
         "description":"Query to return wkt for cube",
         "query_type":"cube",
         "output_formats":[
            "CoverageJSON",
            "GRIB",
            "NetCDF",
            "COGeotiff"
         ],
         "default_output_format":"CoverageJSON"
      },
      "trajectory":{
         "title":"Trajectory Query",
         "description":"Query to return wkt for trajectory",
         "query_type":"trajectory",
         "output_formats":[
            "CoverageJSON",
            "NetCDF"
         ],
         "default_output_format":"CoverageJSON"
      },
      "corridor":{
         "title":"Corridor Query",
         "description":"Query to return wkt for corridor",
         "query_type":"corridor",
         "output_formats":[
            "CoverageJSON",
            "NetCDF"
         ],
         "default_output_format":"CoverageJSON"
      }
   },
   "output_formats":[
      "CoverageJSON",
      "GRIB",
      "NetCDF",
      "COGeotiff"
   ],
   "crs":[
      {
         "id":"EPSG:4326",
         "wkt":"GEOGCS['unknown',DATUM['WGS_1984',SPHEROID['WGS 84',6378137,298.257223563,AUTHORITY['EPSG','7030']],AUTHORITY['EPSG','6326']],PRIMEM['Greenwich',0,AUTHORITY['EPSG','8901']],UNIT['degree',0.0174532925199433,AUTHORITY['EPSG','9122']],AXIS['Longitude',EAST],AXIS['Latitude',NORTH]]"
      }
   ],
   "name":"automated_gefsmem_050_ensemble_member_forecast_time0_lat_0_lon_0_ground_or_water_surface_L1",
   "instance":"2022-05-12T00:00:00"
}
```

* With the Collection Metadata in place, the UI for the EDR-API can then populate the custom dimension (ensembles)

![ensemble_ui](https://user-images.githubusercontent.com/43827821/168146504-646cdb1f-bf5a-4635-b954-b28f9bd36b2b.PNG)

* Users can now query by ensemble_member for GEFS (see below)
* Issue I am having for visualization is I don't believe CoverageJSON allows for additional dimensions which keeps us from visualizing the data without modifying the CoverageJSON code.

@http://data-api-c.mdl.nws.noaa.gov/OGC-EDR-API/collections/automated_gefsmem_050_ensemble_member_forecast_time0_lv_ISBL0_lat_0_lon_0_isobaric_surface_pa/instances/2022-05-12T00:00:00/area?coords=POLYGON((-82.468328%2042.295566,-85.045685%2036.917637,-73.236703%2036.012648,-71.127957%2042.779251,-82.468328%2042.295566))&parameter-name=TMP_P1_L100_GLL0&datetime=2022-05-12T00:00:00Z/2022-05-12T00:00:00Z&Z=1000/10000&crs=EPSG:4326&ensemble_member=1/4&f=CoverageJSON@

and a response:

<pre><code class="json">
{
    "domain": {
        "axes": {
            "ensemble_member": {
                "values": [
                    1,
                    2,
                    3,
                    4
                ]
            },
            "t": {
                "values": [
                    "2022-05-12T00:00:00",
                    "2022-05-12T00:00:00"
                ]
            },
            "x": {
                "values": [
                    -85.0,
                    -84.5,
                    -84.0,
                    -83.5,
                    -83.0,
                    -82.5,
                    -82.0,
                    -81.5,
                    -81.0,
                    -80.5,
                    -80.0,
                    -79.5,
                    -79.0,
                    -78.5,
                    -78.0,
                    -77.5,
                    -77.0,
                    -76.5,
                    -76.0,
                    -75.5,
                    -75.0,
                    -74.5,
                    -74.0,
                    -73.5,
                    -73.0,
                    -72.5
                ]
            },
            "y": {
                "values": [
                    36.5,
                    37.0,
                    37.5,
                    38.0,
                    38.5,
                    39.0,
                    39.5,
                    40.0,
                    40.5,
                    41.0,
                    41.5,
                    42.0,
                    42.5
                ]
            },
            "z": {
                "values": [
                    1000.0,
                    5000.0,
                    10000.0
                ]
            }
        },
        "domainType": "Grid",
        "referencing": [
            {
                "coordinates": [
                    "y",
                    "x"
                ],
                "system": {
                    "id": "http://www.opengis.net/def/crs/OGC/1.3/CRS84",
                    "type": "GeographicCRS"
                }
            },
            {
                "coordinates": [
                    "t"
                ],
                "system": {
                    "calendar": "Gregorian",
                    "type": "TemporalRS"
                }
            }
        ],
        "type": "Domain"
    },
    "parameters": {
        "TMP_P1_L100_GLL0": {
            "attrs": {
                "center": "US National Weather Service - NCEP (WMC)",
                "forecast_time": [
                    3
                ],
                "forecast_time_units": "hours",
                "grid_type": "Latitude/longitude",
                "initial_time": "05/12/2022 (00:00)",
                "level_type": "Isobaric surface (Pa)",
                "long_name": "Temperature",
                "parameter_discipline_and_category": "Meteorological products, Temperature",
                "parameter_template_discipline_category_number": [
                    1,
                    0,
                    0,
                    0
                ],
                "production_status": "Operational products",
                "units": "K"
            },
            "description": {
                "en": "Temperature"
            },
            "observedProperty": {
                "label": {
                    "en": "Temperature"
                }
            },
            "unit": {
                "label": {
                    "en": "Temperature"
                },
                "symbol": {
                    "type": "",
                    "value": "K"
                }
            }
        }
    },
    "ranges": {
        "TMP_P1_L100_GLL0": {
            "axisNames": [
                "ensemble_member",
                "t",
                "z",
                "y",
                "x"
            ],
            "dataType": "float",
            "shape": [
                4,
                2,
                3,
                13,
                26
            ],
            "type": "NdArray",
            "values": [            ]
        }
    },
    "type": "Coverage"
}
</code></pre>


## Still to do

* Complete the ingest process so that all forecast times can be recognized by the EDR-API.
* Allow a user to query by this custom dimension.
