```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "properties": {
    "metadata": {
      "properties": {
        "logFileName": {
          "type": "string"
        },
        "maxDurationTime": {
          "type": "integer"
        },
        "odePacketID": {
          "type": "string"
        },
        "odeReceivedAt": {
          "type": "string"
        },
        "odeTimStartDateTime": {
          "type": "string"
        },
        "originIp": {
          "type": "string"
        },
        "payloadType": {
          "type": "string"
        },
        "receivedMessageDetails": {
          "type": "string"
        },
        "recordGeneratedAt": {
          "type": "string"
        },
        "recordGeneratedBy": {
          "type": "string"
        },
        "recordType": {
          "type": "string"
        },
        "sanitized": {
          "type": "boolean"
        },
        "schemaVersion": {
          "type": "integer"
        },
        "securityResultCode": {
          "type": "string"
        },
        "serialId": {
          "properties": {
            "bundleId": {
              "type": "integer"
            },
            "bundleSize": {
              "type": "integer"
            },
            "recordId": {
              "type": "integer"
            },
            "serialNumber": {
              "type": "integer"
            },
            "streamId": {
              "type": "string"
            }
          },
          "required": [
            "recordId",
            "serialNumber",
            "streamId",
            "bundleSize",
            "bundleId"
          ],
          "type": "object"
        }
      },
      "required": [
        "securityResultCode",
        "recordGeneratedBy",
        "schemaVersion",
        "odePacketID",
        "sanitized",
        "recordGeneratedAt",
        "recordType",
        "maxDurationTime",
        "odeTimStartDateTime",
        "receivedMessageDetails",
        "payloadType",
        "serialId",
        "logFileName",
        "odeReceivedAt",
        "originIp"
      ],
      "type": "object"
    },
    "payload": {
      "properties": {
        "data": {
          "properties": {
            "MessageFrame": {
              "properties": {
                "messageId": {
                  "type": "integer"
                },
                "value": {
                  "properties": {
                    "TravelerInformation": {
                      "properties": {
                        "dataFrames": {
                          "properties": {
                            "TravelerDataFrame": {
                              "properties": {
                                "content": {
                                  "properties": {
                                    "advisory": {
                                      "properties": {
                                        "SEQUENCE": {
                                          "items": [
                                            {
                                              "properties": {
                                                "item": {
                                                  "properties": {
                                                    "itis": {
                                                      "type": "integer"
                                                    }
                                                  },
                                                  "required": [
                                                    "itis"
                                                  ],
                                                  "type": "object"
                                                }
                                              },
                                              "required": [
                                                "item"
                                              ],
                                              "type": "object"
                                            },
                                            {
                                              "properties": {
                                                "item": {
                                                  "properties": {
                                                    "itis": {
                                                      "type": "integer"
                                                    }
                                                  },
                                                  "required": [
                                                    "itis"
                                                  ],
                                                  "type": "object"
                                                }
                                              },
                                              "required": [
                                                "item"
                                              ],
                                              "type": "object"
                                            }
                                          ],
                                          "type": "array"
                                        }
                                      },
                                      "required": [
                                        "SEQUENCE"
                                      ],
                                      "type": "object"
                                    }
                                  },
                                  "required": [
                                    "advisory"
                                  ],
                                  "type": "object"
                                },
                                "duratonTime": {
                                  "type": "integer"
                                },
                                "frameType": {
                                  "properties": {
                                    "advisory": {
                                      "type": "string"
                                    }
                                  },
                                  "required": [
                                    "advisory"
                                  ],
                                  "type": "object"
                                },
                                "msgId": {
                                  "properties": {
                                    "roadSignID": {
                                      "properties": {
                                        "mutcdCode": {
                                          "properties": {
                                            "warning": {
                                              "type": "string"
                                            }
                                          },
                                          "required": [
                                            "warning"
                                          ],
                                          "type": "object"
                                        },
                                        "position": {
                                          "properties": {
                                            "lat": {
                                              "type": "integer"
                                            },
                                            "long": {
                                              "type": "integer"
                                            }
                                          },
                                          "required": [
                                            "lat",
                                            "long"
                                          ],
                                          "type": "object"
                                        },
                                        "viewAngle": {
                                          "type": "integer"
                                        }
                                      },
                                      "required": [
                                        "viewAngle",
                                        "mutcdCode",
                                        "position"
                                      ],
                                      "type": "object"
                                    }
                                  },
                                  "required": [
                                    "roadSignID"
                                  ],
                                  "type": "object"
                                },
                                "priority": {
                                  "type": "integer"
                                },
                                "regions": {
                                  "properties": {
                                    "GeographicalPath": {
                                      "properties": {
                                        "anchor": {
                                          "properties": {
                                            "lat": {
                                              "type": "integer"
                                            },
                                            "long": {
                                              "type": "integer"
                                            }
                                          },
                                          "required": [
                                            "lat",
                                            "long"
                                          ],
                                          "type": "object"
                                        },
                                        "closedPath": {
                                          "properties": {
                                            "false": {
                                              "type": "string"
                                            }
                                          },
                                          "required": [
                                            "false"
                                          ],
                                          "type": "object"
                                        },
                                        "description": {
                                          "properties": {
                                            "path": {
                                              "properties": {
                                                "offset": {
                                                  "properties": {
                                                    "xy": {
                                                      "properties": {
                                                        "nodes": {
                                                          "properties": {
                                                            "NodeXY": {
                                                              "items": [
                                                                {
                                                                  "properties": {
                                                                    "delta": {
                                                                      "properties": {
                                                                        "node-LatLon": {
                                                                          "properties": {
                                                                            "lat": {
                                                                              "type": "integer"
                                                                            },
                                                                            "lon": {
                                                                              "type": "integer"
                                                                            }
                                                                          },
                                                                          "required": [
                                                                            "lon",
                                                                            "lat"
                                                                          ],
                                                                          "type": "object"
                                                                        }
                                                                      },
                                                                      "required": [
                                                                        "node-LatLon"
                                                                      ],
                                                                      "type": "object"
                                                                    }
                                                                  },
                                                                  "required": [
                                                                    "delta"
                                                                  ],
                                                                  "type": "object"
                                                                },
                                                                {
                                                                  "properties": {
                                                                    "delta": {
                                                                      "properties": {
                                                                        "node-LatLon": {
                                                                          "properties": {
                                                                            "lat": {
                                                                              "type": "integer"
                                                                            },
                                                                            "lon": {
                                                                              "type": "integer"
                                                                            }
                                                                          },
                                                                          "required": [
                                                                            "lon",
                                                                            "lat"
                                                                          ],
                                                                          "type": "object"
                                                                        }
                                                                      },
                                                                      "required": [
                                                                        "node-LatLon"
                                                                      ],
                                                                      "type": "object"
                                                                    }
                                                                  },
                                                                  "required": [
                                                                    "delta"
                                                                  ],
                                                                  "type": "object"
                                                                }
                                                              ],
                                                              "type": "array"
                                                            }
                                                          },
                                                          "required": [
                                                            "NodeXY"
                                                          ],
                                                          "type": "object"
                                                        }
                                                      },
                                                      "required": [
                                                        "nodes"
                                                      ],
                                                      "type": "object"
                                                    }
                                                  },
                                                  "required": [
                                                    "xy"
                                                  ],
                                                  "type": "object"
                                                }
                                              },
                                              "required": [
                                                "offset"
                                              ],
                                              "type": "object"
                                            }
                                          },
                                          "required": [
                                            "path"
                                          ],
                                          "type": "object"
                                        },
                                        "direction": {
                                          "type": "integer"
                                        },
                                        "directionality": {
                                          "properties": {
                                            "both": {
                                              "type": "string"
                                            }
                                          },
                                          "required": [
                                            "both"
                                          ],
                                          "type": "object"
                                        },
                                        "laneWidth": {
                                          "type": "integer"
                                        }
                                      },
                                      "required": [
                                        "closedPath",
                                        "anchor",
                                        "laneWidth",
                                        "directionality",
                                        "description",
                                        "direction"
                                      ],
                                      "type": "object"
                                    }
                                  },
                                  "required": [
                                    "GeographicalPath"
                                  ],
                                  "type": "object"
                                },
                                "sspLocationRights": {
                                  "type": "integer"
                                },
                                "sspMsgRights1": {
                                  "type": "integer"
                                },
                                "sspMsgRights2": {
                                  "type": "integer"
                                },
                                "sspTimRights": {
                                  "type": "integer"
                                },
                                "startTime": {
                                  "type": "integer"
                                },
                                "startYear": {
                                  "type": "integer"
                                }
                              },
                              "required": [
                                "regions",
                                "duratonTime",
                                "sspMsgRights1",
                                "sspMsgRights2",
                                "sspTimRights",
                                "startYear",
                                "sspLocationRights",
                                "frameType",
                                "msgId",
                                "startTime",
                                "priority",
                                "content"
                              ],
                              "type": "object"
                            }
                          },
                          "required": [
                            "TravelerDataFrame"
                          ],
                          "type": "object"
                        },
                        "msgCnt": {
                          "type": "integer"
                        },
                        "packetID": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "packetID",
                        "dataFrames",
                        "msgCnt"
                      ],
                      "type": "object"
                    }
                  },
                  "required": [
                    "TravelerInformation"
                  ],
                  "type": "object"
                }
              },
              "required": [
                "messageId",
                "value"
              ],
              "type": "object"
            }
          },
          "required": [
            "MessageFrame"
          ],
          "type": "object"
        },
        "dataType": {
          "type": "string"
        }
      },
      "required": [
        "data",
        "dataType"
      ],
      "type": "object"
    }
  },
  "required": [
    "metadata",
    "payload"
  ],
  "type": "object"
}