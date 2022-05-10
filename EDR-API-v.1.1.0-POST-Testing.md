# POST Testing Between the following implementations:

* http://data-api-c.mdl.nws.noaa.gov/OGC-EDR-API
* http://labs.metoffice.gov.uk/edr

# What to test
* Thredds based GFS collections
* X-www-form-urlencoded

## Thredds Isobaric Based Collections for GFS

### NWS - gfs_025_time3-isobaric1-lat-lon

**Time Series Position Query**

Postman:
![NWS-edr-gfs-isobaric-position](https://user-images.githubusercontent.com/43827821/167674445-e6188fc0-22f9-47b3-97dd-8b361da7f937.PNG)

Swagger:
![NWS-edr-gfs-isobaric-position-swagger](https://user-images.githubusercontent.com/43827821/167673896-3535dc34-7a53-454d-9af4-24579173e54c.PNG)

**Time Series Area Query**

Postman:
![NWS-edr-gfs-isobaric-area](https://user-images.githubusercontent.com/43827821/167660748-c0a3ba3e-a3b4-4acb-8a60-5eb154a26027.PNG)

Swagger:
![NWS-edr-gfs-isobaric-area-swagger](https://user-images.githubusercontent.com/43827821/167675402-b47f57db-8756-40e3-96b7-3aa767122c69.PNG)

### UK Met Office - gfs-isobaric_data


**Time Series Position Query**

Postman:
![UKMO-edr-gfs-isobaric-position](https://user-images.githubusercontent.com/43827821/167676268-bcf5738b-a732-475d-883b-3306eab3326e.PNG)

Swagger:
![UKMO-edr-gfs-isobaric-position-swagger](https://user-images.githubusercontent.com/43827821/167678643-390e4561-2a52-4f54-87c1-ba5f4b4624bc.PNG)

**Time Series Area Query**

Postman:
![UKMO-edr-gfs-isobaric-area](https://user-images.githubusercontent.com/43827821/167660746-b705099b-54f0-4177-9ae5-423edfff4b0b.PNG)

Swagger:

# Comparison of OpenAPI Definitions Regarding POST

## NWS

```json
"post":{
   "tags":[
      "Collection metadata"
   ],
   "summary":"List data instances of {collectionId}",
   "description":"This will provide list of the avalable instances of the collection Use content negotiation to request HTML or JSON.",
   "operationId":"postCollectionInstances",
   "requestBody":{
      "content":{
         "application/x-www-form-urlencoded":{
            "schema":{
               "type":"object",
               "properties":{
                  "f":{
                     "type":"string"
                  }
               }
            }
         }
      }
   },
   "parameters":[
      {
         "$ref":"parameters/collectionId.yaml"
      }
   ],
   "responses":{
      "200":{
         "description":"Metadata about the instance of {collectionId} collection shared by this API.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"schemas/instances.yaml"
               }
            },
            "text/html":{
               "schema":{
                  "type":"string"
               }
            }
         }
      },
      "default":{
         "description":"An error occured.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"schemas/exception.yaml"
               }
            },
            "text/html":{
               "schema":{
                  "type":"string"
               }
            }
         }
      }
   }
}
},
```

## UK Met Office



# Issues Found and Addressed During POST Testing

### NWS Implementation Issues/Fixes During Testing
* ~~Appears to be a coordinate issue with x for the NWS implementation of Thredds~~ Fixed
* ~~Appears that NWS implementation can’t query for a single time for Thredds~~ Fixed
* ~~NWS implementation is not sending back “application/json” in response header for Thredds~~ Fixed

### UKMO Implementation Issues/Fixes During Testing
* Appears that the UKMO errors for position on query for a single time using Thredds. - Position Tests for UKMO don't determine single zedd
![ukmo_error_single_time](https://user-images.githubusercontent.com/43827821/167672518-bb96add4-c7dd-4fdc-931c-7863997be7c8.PNG)
* Appears that UKMO errors for position on query for a single zedd using Thredds - Position Tests for UKMO don't determine single time
![ukmo_error_single_zedd](https://user-images.githubusercontent.com/43827821/167669025-c581ac9c-9af0-4e63-8392-d84602ce2b84.PNG)

