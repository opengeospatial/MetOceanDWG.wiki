# POST Testing Between the following implementations:

* http://data-api-c.mdl.nws.noaa.gov/OGC-EDR-API
* http://labs.metoffice.gov.uk/edr

# What to test
* Thredds based GFS collections
* x-www-form-urlencoded

## Thredds Isobaric Based Collection for GFS 0.25 Degree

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
**At time of testing, an error appeared. Replace this image later**
![UKMO-edr-gfs-isobaric-area-swagger](https://user-images.githubusercontent.com/43827821/167706103-6d650139-8220-4b00-a8ef-95fe91b4306b.PNG)

# Comparison of OpenAPI Definitions Regarding POST

## NWS

```json
"post":{
   "tags":[
      "Collection data queries"
   ],
   "summary":"Query end point for position queries  of collection {collectionId}",
   "description":"Query end point for position queries",
   "operationId":"postDataForPoint",
   "requestBody":{
      "content":{
         "application/x-www-form-urlencoded":{
            "schema":{
               "type":"object",
               "properties":{
                  "coords":{
                     "type":"string"
                  },
                  "z":{
                     "type":"string"
                  },
                  "datetime":{
                     "type":"string"
                  },
                  "parameter-name":{
                     "type":"string"
                  },
                  "crs":{
                     "type":"string"
                  },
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
         "description":"Data ranges required to construct valid queries for the choosen data collection",
         "content":{
            "application/prs.coverage+json":{
               "schema":{
                  "$ref":"schemas/coverageJSON.yaml"
               }
            },
            "application/geo+json":{
               "schema":{
                  "$ref":"schemas/edrFeatureCollectionGeoJSON.yaml"
               }
            },
            "application/x-netcdf":{
               
            },
            "text/xml":{
               
            }
         }
      },
      "202":{
         "description":"Data request still being processed"
      },
      "308":{
         "description":"Request will take a significant time to process"
      },
      "400":{
         "description":"Invalid request.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"schemas/exception.yaml"
               }
            },
            "text/xml":{
               
            }
         }
      },
      "404":{
         "description":"Requested data not found.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"schemas/exception.yaml"
               }
            },
            "text/xml":{
               
            }
         }
      },
      "413":{
         "description":"Requested data volume to large to be handled by this service.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"schemas/exception.yaml"
               }
            },
            "text/xml":{
               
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

```json
"post":{
   "responses":{
      "200":{
         "description":"Data ranges required to construct valid queries for the choosen data collection",
         "content":{
            "application/prs.coverage+json":{
               "schema":{
                  "$ref":"https://raw.githubusercontent.com/opengeospatial/ogcapi-environmental-data-retrieval/master/standard/openapi/schemas/coverageJSON.yaml"
               }
            }
         }
      },
      "202":{
         "description":"Data request still being processed"
      },
      "308":{
         "description":"Request will take a significant time to process"
      },
      "400":{
         "description":"Invalid request.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"https://raw.githubusercontent.com/opengeospatial/ogcapi-common/master/core/openapi/schemas/exception.yaml"
               }
            }
         }
      },
      "404":{
         "description":"Requested data not found.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"https://raw.githubusercontent.com/opengeospatial/ogcapi-common/master/core/openapi/schemas/exception.yaml"
               }
            }
         }
      },
      "413":{
         "description":"Requested data volume to large to be handled by this service.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"https://raw.githubusercontent.com/opengeospatial/ogcapi-common/master/core/openapi/schemas/exception.yaml"
               }
            }
         }
      },
      "default":{
         "description":"An error occured.",
         "content":{
            "application/json":{
               "schema":{
                  "$ref":"https://raw.githubusercontent.com/opengeospatial/ogcapi-common/master/core/openapi/schemas/exception.yaml"
               },
               "text/html":{
                  "schema":{
                     "type":"string"
                  }
               }
            }
         }
      }
   },
   "tags":[
      "gfs-mixing ratio isobaric"
   ],
   "summary":"GFS isobaric mising ratios Position Query",
   "description":"GFS Forecast isobaric mising ratio data from Thredds Position Query for an instance of a collection",
   "operationId":"gfs-mixing_ratio_isobaric_pipoint_collections__collection_id__instances__instance_id__position_post",
   "requestBody":{
      "content":{
         "application/x-www-form-urlencoded":{
            "schema":{
               "$ref":"#/components/schemas/Body_pipoint_collections__collection_id__instances__instance_id__position_post"
            }
         }
      }
   }
}
},
```
which references:

```json
"Body_pipoint_collections__collection_id__instances__instance_id__position_post":{
   "title":"Body_pipoint_collections__collection_id__instances__instance_id__position_post",
   "type":"object",
   "properties":{
      "coords":{
         "title":"Coords",
         "type":"string",
         "description":"location(s) to return data for, the coordinates are defined by a Well Known Text (wkt) string. to retrieve a single location POINT(x y) i.e. POINT(0 51.48) for Greenwich, London And for a list of locations MULTIPOINT((x y),(x1 y1),(x2 y2),(x3 y3)) i.e. MULTIPOINT((-77 38.9),(2.35 48.85),(116.38 39.92),(149.1 -35.29),(-0.1 51.5)) see http://portal.opengeospatial.org/files/?artifact_id=25355 and https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry the coordinate values will depend on the CRS parameter, if this is not defined the values will be assumed to WGS84 values (i.e x=longitude and y=latitude)"
      },
      "parameter-name":{
         "title":"Parameter-Name",
         "type":"array",
         "items":{
            "type":"string"
         },
         "description":"comma delimited list of parameters to retrieve data for. Valid parameters are listed in the collections metadata"
      },
      "datetime":{
         "title":"Datetime",
         "type":"string",
         "description":"Either a date-time or a period string that adheres to RFC 3339. Examples: A date-time: 2018-02-12T23:20:50Z, A period: 2018-02-12T00:00:00Z/2018-03-18T12:31:12Z or 2018-02-12T00:00:00Z/P1M6DT12H31M12S Only features that have a temporal property that intersects the value of time are selected. If a feature has multiple temporal properties, it is the decision of the server whether only a single temporal property is used to determine the extent or all relevant temporal properties."
      },
      "z":{
         "title":"Z",
         "type":"string",
         "description":"the height to return data for"
      },
      "crs":{
         "title":"Crs",
         "type":"string",
         "description":"identifier (id) of the coordinate system to return data in list of valid crs locations for the chosen collection are defined in the metadata responses. If not supplied the coordinate reference system will default to WGS84."
      },
      "f":{
         "title":"F",
         "type":"string",
         "description":"Format to return query results in"
      }
   }
},
```

### Summary

* Fundamentally, the two implementations operate in the same way, using the requestBody attribute

NWS
```json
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
```
UKMO
```json
"requestBody":{
   "content":{
      "application/x-www-form-urlencoded":{
         "schema":{
            "$ref":"#/components/schemas/Body_piradius_collections__collection_id__instances__instance_id__radius_post"
         }
      }
   }
}
```

* UKMO is much more descriptive in their definition with each individual collection pointing to a schema.
* NWS is more broad in describing the type of collection, and taking in collection_id as an argument.

# Follow up actions

* We have decent agreement on a general approach for POST. However, we will want to define a specific schema for describing the POST request. All of the testing showed a POST Content-Type of x-www-form-urlencoded, but you could see this changing to application/json, or both could be supported.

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

# Using JSON payloads

In addition to support `application/x-www-form-urlencoded`, POST requests can/should accept a JSON payload:

```json
  "requestBody": {
    "content": {
      "application/json": {
        "schema": {
          "type": "object",
          "properties": {
            "coords": {
              "type": "string"
            },
            "z": {
              "type": "string"
            },
            "datetime": {
              "type": "string"
            },
            "parameter-name": {
              "type": "string"
            },
            "crs": {
              "type": "string"
            },
            "f": {
              "type": "string"
            }
          }
        }
      }
    }
  }
```

Example request:

```bash
curl -X POST -d @/path/to/request.json http://example.org/api/collections/foo/position
```
