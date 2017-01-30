
Over an SNMP Protocol, the ODE can ping and assess the health of an existing Road Side Unit to ensure the system is up and running. To trigger a specific heartbeat call, the ODE provides two separate interfaces to deploy a message to an RSU.



##Query Parameters
To make a heartbeat call, a user must provide two pieces of information to identify the device and the information the user is attempting to capture.

**IP Address:** The published ip address of the device. 

**SNMP OID Value:** The numeric OID of the desired information.

*The OIDs for the RSUs are specified in the DSRC Roadside Unit (RSU) Specifications Document v4.1. The units also respond to ISO standard OIDs, as demonstrated in the screenshot below.*

## API Details

To get the results from the SNMP protocol, submit a RESTful GET request to the route listed below.

```
/rsuHeartbeat?ip=<ip_address>&oid=<oid_string>
```

You should receive a detailed plain text response that looks like the following example. If the device is off, a 4 second timeout will occur and the ODE will indicate this with an "[ERROR] Empty response" message. (This specific OID returns the amount of time since the device was last powered on)

```
[1.3.6.1.2.1.1.3.0 = 0:05:12.59]
```

## Web Based View

An additional method way to interact with the heartbeat service is through the existing web interface located at the root of the application. On it, a user will see a section for RSU SNMP Query and may enter in the same IP and OID information as the API Endpoint.

![RSU Status](images/rsu_query.png)

### Additional Features/ Discussion Points

- SNMP v3 discussion needed surrounding v2, v1 support
	- V3 username/password
- Should the responses from the application be in a standard format? (JSON)



