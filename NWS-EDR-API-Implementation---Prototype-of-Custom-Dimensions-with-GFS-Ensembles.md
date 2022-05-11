## Goals

* Download the GFS Ensemble members from https://nomads.ncep.noaa.gov/pub/data/nccf/com/gens/prod/gefs.20220511/00/atmos/pgrb2ap5/. Note, it will be any file that begins with "gep" to get the individual members.
* Create a concatenated Xarray Dataset Object that has "ensemble_member" as a new dimension. Make sure to use open_mfdataset and a preprocess function.
* Demonstrate the ability to query by this new dimension.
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

## Demonstration