Over an SNMP Protocol, the ODE can ping and assess the health of an existing Road Side Unit to ensure the system is up and running. To trigger a specific heartbeat call, the ODE provide two separate interfaces to deploy a message to an RSU.

![RSU Status](images/rsu_query.png)

##Query Parameters
To make a heartbeat call, it must include two pieces of information to identify the device and the information the user is attempting to capture.

**IP Address:** The published ip address of the device. 

**SNMP OID Value:** The OID value for the details of the RSU

*The OID's for the RSU's are specified in the OID Specifications Document v4.1, but they also response to generalized iso(built-in) SNMP commands as demonstrated in the screenshot*

## API Details

```
GET /rsuHeartbeat?ip=<ip_address>&oid=<oid_string>
```

## Web Based View

An additional method way to interact with the heartbeat service is through an existing web interface located at the root of the application. On it, a user will see a section for RSU SNMP Query and enter in the same corresponding information as the API Endpoint.

With a successfully running ODE, you should be able to access the web-based RSU Testing interface at `localhost:8080/`

### Additional Features/ Discussion Points

- SNMP v3 discussion needed surrounding v2, v1 support and what versions should be supported
	- V3 username/password
- Documentation for the specific OID's for the RSU and what they can be used to test



