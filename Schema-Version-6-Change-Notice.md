
# Change Notes

The following changes are included in `schemaVersion=6` implementation:
1.	Traveler Information Message (TIM) broadcast requests are published into a new `topic.J2735TimBroadcastJson` (see [Sample topic.J2735TimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicj2735timbroadcastjson)). These messages comply with SAE J2735 2016 standard definition of TIM messages. The existing `topic.OdeTimBroadcastJson` (see [Sample topic.OdeTimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicodetimbroadcastjson)) still provides the TIM message broadcast request made by the Transportation Management Center (TMC), received, processed and broadcast by ODE to all designated recipients, i.e. Road Side Unit (RSU), and/or U.S. DOT Situation Data Warehouse (SDW). The schema of the metadata for the new topic is described in `docs/ODE_Output_Schema_Reference.docx` and the payload schema is specified by J2735 standard and consistent with Recevied TIM messages. In summary, new `request` data structure has been included in the output `metadata`. 
2.	`request` structure has also been added to `topic.OdeTimBroadcastPojo` and `topic.OdeTimBroadcastJson` metadata structure.
3.	`index` element has been removed from the `payload/data` structure. In its stead, `rsuIndex` element has been added to each RSU object in `metadata/request/rsus` array. It provides the same information as the prior `payload/data/index` element except that now there can be a unique index for each RSU.
4.	`docker-compose.yml` file has been upgraded to `version: '3'`
5.	`jpo-cvdp` submodule and correspondingly a new `docker-compose-ppm-nsv.yml` file has been provided which does not utilize a docker shared volume for accessing PPM module config and map file. This version was produced to work around potential network restrictions behind corporate firewalls which may not allow sharing files between the docker host and the containers.
6.	`docs/ODESwagger.yaml` and `docs/ODE_Output_Schema_Reference.docx` were updated to reflect the new and modified elements in the ODE output schema, specifically for the new `topic.J2735TimBroadcastJson`(see See [Sample TIM Broadcast REST Request](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-tim-broadcast-rest-api-request)). The changes to the REST API schema include a) the repositioning of rsua, snmp and sdw objects from the parent JSON object to a new `request` object and b) the repositioning of `payload/data/index` into each RSU object in `metadata/request/rsus`.
7.	ODE timestamp format was modified to be fully compliant with ISO date/time format by eliminating the non-standard `[ZoneID]` component following the ISO timestamp.
8.	` jpo-s3-deposit	` and ` jpo-security-svcs` submodules’ Maven build scripts were updated to perform the build inside the docker image process and enable it to be occur when the parent module `jpo-ode` docker image is being built. Previously, the submodules needed to be compiled separately and manually before the container image were to be built and that caused issues with old image being deployed in the container if the separate build was not done in advance.
9.	` jpo-security-svcs` submodule will now log a warning and return a message in the REST response if required configuration parameters are not set. The response status will also be a 404, "Not Found". The response may look like the following:
```
{
  "result": "<The received message unsigned and unchanged>",
  "warn": "Properties sec.cryptoServiceBaseUri=<value of sec.cryptoServiceBaseUri>, sec.cryptoServiceEndpointSignPath=<value of sec.cryptoServiceEndpointSignPath > Not defined. Returning the message unchanged."
}
```

# Sample TIM Broadcast REST API Request

```
{
  "request": {
    "rsus": [
      {
        "rsuIndex": "10",
        "rsuTarget": "127.0.0.1",
        "rsuUsername": "v3user",
        "rsuPassword": "password",
        "rsuRetries": "0",
        "rsuTimeout": "2000"
      },
      {
        "rsuIndex": "10",
        "rsuTarget": "127.0.0.2",
        "rsuUsername": "v3user",
        "rsuPassword": "password",
        "rsuRetries": "1",
        "rsuTimeout": "1000"
      },
      {
        "rsuIndex": "10",
        "rsuTarget": "127.0.0.3",
        "rsuUsername": "v3user",
        "rsuPassword": "password",
        "rsuRetries": "1",
        "rsuTimeout": "1000"
      }
    ],
    "snmp": {
      "rsuid": "00000083",
      "msgid": "31",
      "mode": "1",
      "channel": "178",
      "interval": "2",
      "deliverystart": "2017-06-01T17:47:11-05:00",
      "deliverystop": "2018-01-01T17:47:11-05:15",
      "enable": "1",
      "status": "4"
    }
  },
  "tim": {
    "msgCnt": "13",
    "timeStamp": "2017-03-13T01:07:11-05:00",
    "packetID": "EC9C236B0000000000",
    "urlB": "null",
    "dataframes": [
      {
        "sspTimRights": "0",
        "frameType": "advisory",
        "msgId": {
          "roadSignID": {
            "position": {
              "latitude": "41.678473",
              "longitude": "-108.782775",
              "elevation": "917.1432"
            },
            "viewAngle": "1010101010101010",
            "mutcdCode": "warning",
            "crc": "0000000000000000"
          }
        },
        "startDateTime": "2017-12-01T17:47:11-05:00",
        "durationTime": "22",
        "priority": "0",
        "sspLocationRights": "3",
        "regions": [
          {
            "name": "bob",
            "regulatorID": "23",
            "segmentID": "33",
            "anchorPosition": {
              "latitude": "41.678473",
              "longitude": "-108.782775",
              "elevation": "917.1432"
            },
            "laneWidth": "7",
            "directionality": "3",
            "closedPath": "false",
            "direction": "1010101010101010",
            "description": "geometry",
            "geometry": {
              "direction": "1010101010101010",
              "extent": "1",
              "laneWidth": "33",
              "circle": {
                "position": {
                  "latitude": "41.678473",
                  "longitude": "-108.782775",
                  "elevation": "917.1432"
                },
                "radius": "15",
                "units": "7"
              }
            }
          }
        ],
        "sspMsgTypes": "2",
        "sspMsgContent": "3",
        "content": "Advisory",
        "items": [
          "125",
          "some text",
          "250",
          "'98765"
        ],
        "url": "null"
      }
    ]
  }
}
```

# Sample topic.OdeTimBroadcastJson

```
{
  "metadata": {
    "request": {
      "ode": {
        "verb": "POST",
        "version": 3
      },
      "sdw": {
        "recordId": "D69A0A12",
        "serviceRegion": {
          "nwCorner": {
            "latitude": 41.715253,
            "longitude": -106.229851
          },
          "seCorner": {
            "latitude": 40.227193,
            "longitude": -104.620706
          }
        },
        "ttl": "oneminute"
      },
      "rsus": {
        "rsus": [
          {
            "rsuTarget": "127.0.0.1",
            "rsuUsername": "v3user",
            "rsuRetries": 0,
            "rsuTimeout": 2000,
            "rsuPassword": "*",
            "rsuIndex": 10
          },
          {
            "rsuTarget": "127.0.0.2",
            "rsuUsername": "v3user",
            "rsuRetries": 1,
            "rsuTimeout": 1000,
            "rsuPassword": "*",
            "rsuIndex": 10
          },
          {
            "rsuTarget": "127.0.0.3",
            "rsuUsername": "v3user",
            "rsuRetries": 1,
            "rsuTimeout": 1000,
            "rsuPassword": "*",
            "rsuIndex": 10
          }
        ]
      },
      "snmp": {
        "mode": 1,
        "deliverystop": "2018-01-01T17:47:11-05:15",
        "rsuid": "00000083",
        "deliverystart": "2017-06-01T17:47:11-05:00",
        "enable": 1,
        "channel": 178,
        "msgid": 31,
        "interval": 2,
        "status": 4
      }
    },
    "recordGeneratedBy": "TMC",
    "schemaVersion": 6,
    "payloadType": "us.dot.its.jpo.ode.model.OdeTimPayload",
    "serialId": {
      "recordId": 0,
      "serialNumber": 4,
      "streamId": "c1786a68-300c-4a7e-9a7f-f42f56fec198",
      "bundleSize": 1,
      "bundleId": 4
    },
    "sanitized": false,
    "recordGeneratedAt": "2018-12-08T04:48:32.658Z",
    "odeReceivedAt": "2018-12-13T17:50:24.157Z"
  },
  "payload": {
    "data": {
      "AdvisorySituationData": {
        "recordID": "D69A0A12",
        "timeToLive": 0,
        "serviceRegion": {
          "nwCorner": {
            "lat": 417152530,
            "long": -1062298510
          },
          "seCorner": {
            "lat": 402271930,
            "long": -1046207060
          }
        },
        "asdmDetails": {
          "advisoryMessage": {
            "Ieee1609Dot2Data": {
              "protocolVersion": 3,
              "content": {
                "unsecuredData": {
                  "MessageFrame": {
                    "messageId": 31,
                    "value": {
                      "TravelerInformation": {
                        "timeStamp": 491328,
                        "packetID": "EC9C236B0000000000",
                        "urlB": null,
                        "dataFrames": {
                          "TravelerDataFrame": [
                            {
                              "regions": {
                                "GeographicalPath": [
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  },
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  }
                                ]
                              },
                              "duratonTime": 22,
                              "sspMsgRights1": 2,
                              "sspMsgRights2": 3,
                              "startYear": 2017,
                              "msgId": {
                                "roadSignID": {
                                  "crc": "0000",
                                  "viewAngle": 1010101010101010,
                                  "mutcdCode": {
                                    "warning": ""
                                  },
                                  "position": {
                                    "elevation": 9171,
                                    "lat": 416784730,
                                    "long": -1087827750
                                  }
                                }
                              },
                              "priority": 0,
                              "content": {
                                "advisory": {
                                  "SEQUENCE": [
                                    {
                                      "item": {
                                        "itis": 125
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": "some text"
                                      }
                                    },
                                    {
                                      "item": {
                                        "itis": 250
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": 98765
                                      }
                                    }
                                  ]
                                }
                              },
                              "url": null,
                              "sspTimRights": 0,
                              "sspLocationRights": 3,
                              "frameType": {
                                "advisory": ""
                              },
                              "startTime": 482327
                            },
                            {
                              "regions": {
                                "GeographicalPath": [
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  },
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  }
                                ]
                              },
                              "duratonTime": 22,
                              "sspMsgRights1": 2,
                              "sspMsgRights2": 3,
                              "startYear": 2017,
                              "msgId": {
                                "roadSignID": {
                                  "crc": "0000",
                                  "viewAngle": 1010101010101010,
                                  "mutcdCode": {
                                    "warning": ""
                                  },
                                  "position": {
                                    "elevation": 9171,
                                    "lat": 416784730,
                                    "long": -1087827750
                                  }
                                }
                              },
                              "priority": 0,
                              "content": {
                                "advisory": {
                                  "SEQUENCE": [
                                    {
                                      "item": {
                                        "itis": 125
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": "some text"
                                      }
                                    },
                                    {
                                      "item": {
                                        "itis": 250
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": 98765
                                      }
                                    }
                                  ]
                                }
                              },
                              "url": null,
                              "sspTimRights": 0,
                              "sspLocationRights": 3,
                              "frameType": {
                                "advisory": ""
                              },
                              "startTime": 482327
                            }
                          ]
                        },
                        "msgCnt": 13
                      }
                    }
                  }
                }
              }
            }
          },
          "startTime": {
            "month": 6,
            "hour": 17,
            "year": 2017,
            "day": 1,
            "minute": 47
          },
          "stopTime": {
            "month": 1,
            "hour": 17,
            "year": 2018,
            "day": 1,
            "minute": 47
          },
          "distType": "03",
          "asdmType": 2,
          "asdmID": "64060C15"
        },
        "requestID": "64060C15",
        "groupID": "00000000",
        "dialogID": 156,
        "seqID": 5
      }
    },
    "dataType": "TravelerInformation"
  }
}
```


# Sample topic.J2735TimBroadcastJson

```
{
  "metadata": {
    "request": {
      "ode": {
        "verb": "POST",
        "version": 3
      },
      "sdw": {
        "recordId": "D69A0A12",
        "serviceRegion": {
          "nwCorner": {
            "latitude": 41.715253,
            "longitude": -106.229851
          },
          "seCorner": {
            "latitude": 40.227193,
            "longitude": -104.620706
          }
        },
        "ttl": "oneminute"
      },
      "rsus": {
        "rsus": [
          {
            "rsuTarget": "127.0.0.1",
            "rsuUsername": "v3user",
            "rsuRetries": 0,
            "rsuTimeout": 2000,
            "rsuPassword": "*",
            "rsuIndex": 10
          },
          {
            "rsuTarget": "127.0.0.2",
            "rsuUsername": "v3user",
            "rsuRetries": 1,
            "rsuTimeout": 1000,
            "rsuPassword": "*",
            "rsuIndex": 10
          },
          {
            "rsuTarget": "127.0.0.3",
            "rsuUsername": "v3user",
            "rsuRetries": 1,
            "rsuTimeout": 1000,
            "rsuPassword": "*",
            "rsuIndex": 10
          }
        ]
      },
      "snmp": {
        "mode": 1,
        "deliverystop": "2018-01-01T17:47:11-05:15",
        "rsuid": "00000083",
        "deliverystart": "2017-06-01T17:47:11-05:00",
        "enable": 1,
        "channel": 178,
        "msgid": 31,
        "interval": 2,
        "status": 4
      }
    },
    "recordGeneratedBy": "TMC",
    "schemaVersion": 6,
    "payloadType": "us.dot.its.jpo.ode.model.OdeTimPayload",
    "serialId": {
      "recordId": 0,
      "serialNumber": 4,
      "streamId": "c1786a68-300c-4a7e-9a7f-f42f56fec198",
      "bundleSize": 1,
      "bundleId": 4
    },
    "sanitized": false,
    "recordGeneratedAt": "2018-12-08T04:48:32.658Z",
    "odeReceivedAt": "2018-12-13T17:50:24.157Z"
  },
  "payload": {
    "data": {
      "AdvisorySituationData": {
        "recordID": "D69A0A12",
        "timeToLive": 0,
        "serviceRegion": {
          "nwCorner": {
            "lat": 417152530,
            "long": -1062298510
          },
          "seCorner": {
            "lat": 402271930,
            "long": -1046207060
          }
        },
        "asdmDetails": {
          "advisoryMessage": {
            "Ieee1609Dot2Data": {
              "protocolVersion": 3,
              "content": {
                "unsecuredData": {
                  "MessageFrame": {
                    "messageId": 31,
                    "value": {
                      "TravelerInformation": {
                        "timeStamp": 491328,
                        "packetID": "EC9C236B0000000000",
                        "urlB": null,
                        "dataFrames": {
                          "TravelerDataFrame": [
                            {
                              "regions": {
                                "GeographicalPath": [
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  },
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  }
                                ]
                              },
                              "duratonTime": 22,
                              "sspMsgRights1": 2,
                              "sspMsgRights2": 3,
                              "startYear": 2017,
                              "msgId": {
                                "roadSignID": {
                                  "crc": "0000",
                                  "viewAngle": 1010101010101010,
                                  "mutcdCode": {
                                    "warning": ""
                                  },
                                  "position": {
                                    "elevation": 9171,
                                    "lat": 416784730,
                                    "long": -1087827750
                                  }
                                }
                              },
                              "priority": 0,
                              "content": {
                                "advisory": {
                                  "SEQUENCE": [
                                    {
                                      "item": {
                                        "itis": 125
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": "some text"
                                      }
                                    },
                                    {
                                      "item": {
                                        "itis": 250
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": 98765
                                      }
                                    }
                                  ]
                                }
                              },
                              "url": null,
                              "sspTimRights": 0,
                              "sspLocationRights": 3,
                              "frameType": {
                                "advisory": ""
                              },
                              "startTime": 482327
                            },
                            {
                              "regions": {
                                "GeographicalPath": [
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  },
                                  {
                                    "closedPath": {
                                      "false": ""
                                    },
                                    "anchor": {
                                      "elevation": 9171,
                                      "lat": 416784730,
                                      "long": -1087827750
                                    },
                                    "name": "bob",
                                    "laneWidth": 700,
                                    "directionality": {
                                      "both": ""
                                    },
                                    "description": {
                                      "geometry": {
                                        "extent": 1,
                                        "laneWidth": 3300,
                                        "circle": {
                                          "center": {
                                            "elevation": 9171,
                                            "lat": 416784730,
                                            "long": -1087827750
                                          },
                                          "units": 7,
                                          "radius": 15
                                        },
                                        "direction": 1010101010101010
                                      }
                                    },
                                    "id": {
                                      "id": 33,
                                      "region": 23
                                    },
                                    "direction": 1010101010101010
                                  }
                                ]
                              },
                              "duratonTime": 22,
                              "sspMsgRights1": 2,
                              "sspMsgRights2": 3,
                              "startYear": 2017,
                              "msgId": {
                                "roadSignID": {
                                  "crc": "0000",
                                  "viewAngle": 1010101010101010,
                                  "mutcdCode": {
                                    "warning": ""
                                  },
                                  "position": {
                                    "elevation": 9171,
                                    "lat": 416784730,
                                    "long": -1087827750
                                  }
                                }
                              },
                              "priority": 0,
                              "content": {
                                "advisory": {
                                  "SEQUENCE": [
                                    {
                                      "item": {
                                        "itis": 125
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": "some text"
                                      }
                                    },
                                    {
                                      "item": {
                                        "itis": 250
                                      }
                                    },
                                    {
                                      "item": {
                                        "text": 98765
                                      }
                                    }
                                  ]
                                }
                              },
                              "url": null,
                              "sspTimRights": 0,
                              "sspLocationRights": 3,
                              "frameType": {
                                "advisory": ""
                              },
                              "startTime": 482327
                            }
                          ]
                        },
                        "msgCnt": 13
                      }
                    }
                  }
                }
              }
            }
          },
          "startTime": {
            "month": 6,
            "hour": 17,
            "year": 2017,
            "day": 1,
            "minute": 47
          },
          "stopTime": {
            "month": 1,
            "hour": 17,
            "year": 2018,
            "day": 1,
            "minute": 47
          },
          "distType": "03",
          "asdmType": 2,
          "asdmID": "64060C15"
        },
        "requestID": "64060C15",
        "groupID": "00000000",
        "dialogID": 156,
        "seqID": 5
      }
    },
    "dataType": "TravelerInformation"
  }
}
```



