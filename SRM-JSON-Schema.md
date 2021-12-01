```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "metadata": {
      "type": "object",
      "properties": {
        "originIp": {
          "type": "string"
        },
        "srmSource": {
          "type": "string"
        },
        "logFileName": {
          "type": "string"
        },
        "recordType": {
          "type": "string"
        },
        "securityResultCode": {
          "type": "string"
        },
        "receivedMessageDetails": {
          "type": "object",
          "properties": {
            "locationData": {
              "type": "null"
            },
            "rxSource": {
              "type": "string"
            }
          },
          "required": [
            "locationData",
            "rxSource"
          ]
        },
        "encodings": {
          "type": "null"
        },
        "payloadType": {
          "type": "string"
        },
        "serialId": {
          "type": "object",
          "properties": {
            "streamId": {
              "type": "string"
            },
            "bundleSize": {
              "type": "integer"
            },
            "bundleId": {
              "type": "integer"
            },
            "recordId": {
              "type": "integer"
            },
            "serialNumber": {
              "type": "integer"
            }
          },
          "required": [
            "streamId",
            "bundleSize",
            "bundleId",
            "recordId",
            "serialNumber"
          ]
        },
        "odeReceivedAt": {
          "type": "string"
        },
        "schemaVersion": {
          "type": "integer"
        },
        "maxDurationTime": {
          "type": "integer"
        },
        "odePacketID": {
          "type": "string"
        },
        "odeTimStartDateTime": {
          "type": "string"
        },
        "recordGeneratedAt": {
          "type": "string"
        },
        "recordGeneratedBy": {
          "type": "null"
        },
        "sanitized": {
          "type": "boolean"
        }
      },
      "required": [
        "originIp",
        "srmSource",
        "logFileName",
        "recordType",
        "securityResultCode",
        "receivedMessageDetails",
        "encodings",
        "payloadType",
        "serialId",
        "odeReceivedAt",
        "schemaVersion",
        "maxDurationTime",
        "odePacketID",
        "odeTimStartDateTime",
        "recordGeneratedAt",
        "recordGeneratedBy",
        "sanitized"
      ]
    },
    "payload": {
      "type": "object",
      "properties": {
        "dataType": {
          "type": "string"
        },
        "data": {
          "type": "object",
          "properties": {
            "timeStamp": {
              "type": "integer"
            },
            "second": {
              "type": "integer"
            },
            "sequenceNumber": {
              "type": "integer"
            },
            "requests": {
              "type": "object",
              "properties": {
                "signalRequestPackage": {
                  "type": "array",
                  "items": [
                    {
                      "type": "object",
                      "properties": {
                        "request": {
                          "type": "object",
                          "properties": {
                            "id": {
                              "type": "object",
                              "properties": {
                                "region": {
                                  "type": "integer"
                                },
                                "id": {
                                  "type": "integer"
                                }
                              },
                              "required": [
                                "region",
                                "id"
                              ]
                            },
                            "requestID": {
                              "type": "integer"
                            },
                            "requestType": {
                              "type": "string"
                            },
                            "inBoundLane": {
                              "type": "object",
                              "properties": {
                                "lane": {
                                  "type": "integer"
                                },
                                "approach": {
                                  "type": "integer"
                                },
                                "connection": {
                                  "type": "integer"
                                }
                              },
                              "required": [
                                "lane",
                                "approach",
                                "connection"
                              ]
                            },
                            "outBoundLane": {
                              "type": "object",
                              "properties": {
                                "lane": {
                                  "type": "integer"
                                },
                                "approach": {
                                  "type": "integer"
                                },
                                "connection": {
                                  "type": "integer"
                                }
                              },
                              "required": [
                                "lane",
                                "approach",
                                "connection"
                              ]
                            }
                          },
                          "required": [
                            "id",
                            "requestID",
                            "requestType",
                            "inBoundLane"
                          ]
                        },
                        "minute": {
                          "type": "null"
                        },
                        "second": {
                          "type": "null"
                        },
                        "duration": {
                          "type": "integer"
                        }
                      },
                      "required": [
                        "request"
                      ]
                    }
                  ]
                }
              },
              "required": [
                "signalRequestPackage"
              ]
            },
            "requestor": {
              "type": "object",
              "properties": {
                "id": {
                  "type": "object",
                  "properties": {
                    "entityID": {
                      "type": "string"
                    },
                    "stationID": {
                      "type": "integer"
                    }
                  },
                  "required": [
                    "entityID",
                    "stationID"
                  ]
                },
                "type": {
                  "type": "object",
                  "properties": {
                    "role": {
                      "type": "string"
                    },
                    "subrole": {
                      "type": "string"
                    },
                    "request": {
                      "type": "string"
                    },
                    "iso3883": {
                      "type": "integer"
                    },
                    "hpmsType": {
                      "type": "string"
                    }
                  },
                  "required": [
                    "role"
                  ]
                },
                "position": {
                  "type": "object",
                  "properties": {
                    "position": {
                      "type": "object",
                      "properties": {
                        "lat": {
                          "type": "integer"
                        },
                        "lon": {
                          "type": "integer"
                        },
                        "elevation": {
                          "type": "integer"
                        }
                      },
                      "required": [
                        "lat",
                        "lon"
                      ]
                    },
                    "heading": {
                      "type": "integer"
                    },
                    "speed": {
                      "type": "object",
					  "properties": {
					    "transmisson": {
						  "type": "string"
						},
					    "speed": {
					      "type": "integer"
					    }
					  },
					  "required": [
                        "transmisson",
                        "speed"
                      ]
                    }
                  },
                  "required": [
                    "position"
                  ]
                },
                "name": {
                  "type": "string"
                },
                "routeName": {
                  "type": "string"
                },
                "transitStatus": {
                  "type": "string"
                },
                "transitOccupancy": {
                  "type": "string"
                },
                "transitSchedule": {
                  "type": "integer"
                }
              },
              "required": [
                "id"
              ]
            }
          },
          "required": [
            "requestor"
          ]
        }
      },
      "required": [
        "dataType",
        "data"
      ]
    }
  },
  "required": [
    "metadata",
    "payload"
  ]
}