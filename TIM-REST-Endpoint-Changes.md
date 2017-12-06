The TIM POST REST endpoint (https//ip:port/tim) has been updated as follows:
* **packetID** will now be expected in HEX format. The value must be 9 bytes (18 hex characters) _or less_. For example: 
```
    "packetID": "EC9C236B0000000000"
```

* **msgId** is no longer string data type. Instead the msgId is now a JSON object with the following elements: 
```
        "msgId": {
          "roadSignID": {
            "position": {
              "latitude": "41.678473",
              "longitude": "-108.782775",
              "elevation": "917.1432"
            },
            "viewAngle": "1010101010101010",
            "mutcdCode": "warning",
            "crc": "ABCD"
          },
          "furtherInfoID": "CDEF"
        }
```
Note that `msgId now encapsulates either `roadSignID` or `furtherInfoID`. These elements are mutually exclusive and **only one should exist** in `msgId`. These elements were moved from being directly under a `dataFrame` to be a member of `msgId` and should no longer be present under `dataFrame`. Consequently, `position`, `viewAngle`, `mutcdCode` and `crc` elements moved with `roadSignID` element.

* **frameType** element under a `dataFrame` is expected to be the enumeration string constant name as defined in J2735 `TravelerInfoType` rather than the integer value (ordinal) of the enumeration. Valid values are:
```
          unknown,
          advisory,
          roadSignage,
          commercialSignage
```

* **mutcdCode** element under a `roadSignID` is expected to be the enumeration string constant name as defined in J2735 `MUTCDCode` rather than the integer value (ordinal) of the enumeration. The element name also changed from `mutcd` to `mutcdCode` to be consistent with J2735 element name. Valid values are: 
```
          none,             -- non-MUTCD information
          regulatory,       -- "R" Regulatory signs
          warning,          -- "W" warning signs
          maintenance,      -- "M" Maintenance and construction
          motoristService,  -- Motorist Services
          guide,            -- "G" Guide signs
          rec               -- Recreation and Cultural Interest
```

see `jpo-ode/data/TIM_Message_Testing_Files` folder for sample test JSON data to be used in the REST endpoint.