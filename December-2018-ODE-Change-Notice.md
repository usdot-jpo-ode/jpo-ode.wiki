
# Change Notes

1.	[schemaVersion 6 Changes](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice)
2.	`docker-compose.yml` file has been upgraded to `version: '3'`
3.	`jpo-cvdp` submodule and correspondingly a new `docker-compose-ppm-nsv.yml` file has been provided which does not utilize a docker shared volume for accessing PPM module config and map file. This version was produced to work around potential network restrictions behind corporate firewalls which may not allow sharing files between the docker host and the containers.
4.	`docs/ODESwagger.yaml` and `docs/ODE_Output_Schema_Reference.docx` were updated to reflect the new and modified elements in the ODE output schema, specifically for the new `topic.J2735TimBroadcastJson`(see See [Sample TIM Broadcast REST Request](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-tim-broadcast-rest-api-request)). The changes to the REST API schema include a) the repositioning of rsua, snmp and sdw objects from the parent JSON object to a new `request` object and b) the repositioning of `payload/data/index` into each RSU object in `metadata/request/rsus`.
5.	ODE timestamp format was modified to be fully compliant with ISO date/time format by eliminating the non-standard `[ZoneID]` component following the ISO timestamp.
6.	` jpo-s3-deposit	` and ` jpo-security-svcs` submodules’ Maven build scripts were updated to perform the build inside the docker image process and enable it to be occur when the parent module `jpo-ode` docker image is being built. Previously, the submodules needed to be compiled separately and manually before the container image were to be built and that caused issues with old image being deployed in the container if the separate build was not done in advance.
7.	` jpo-security-svcs` submodule will now log a warning and return a message in the REST response if required configuration parameters are not set. The response status will also be a 404, "Not Found". The response may look like the following:
```
{
  "result": "<The received message unsigned and unchanged>",
  "warn": "Properties sec.cryptoServiceBaseUri=<value of sec.cryptoServiceBaseUri>, sec.cryptoServiceEndpointSignPath=<value of sec.cryptoServiceEndpointSignPath > Not defined. Returning the message unchanged."
}
```
