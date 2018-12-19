### Overview

The ODE now supports a default username and password configuration for RSU authentication.

This document is for users that would like to deposit, delete, or query messages on an RSU without including the credentials in the REST request JSON body. Storing them in the ODE's configuration is more secure.

### Configuration

Notes:
- These options are in decreasing order of precedence, as in having both option 1 and option 2 set means that option 1 will be the one used
- Having the rsuUsername and rsuPassword fields set in the REST JSON body will override all of these
- All RSUs must have the same username and password for this property to work
- Do not include any quotation marks when setting the value

You may set the RSU username and password in one of three places:

1. Set the environment variables `ODE_RSU_USERNAME` and `ODE_RSU_PASSWORD` on your local machine and then build the ODE as usual
2. Set the environment variables in your `.env` file. See [Using-the-.env-configuration-file](Using-the-.env-configuration-file) for more information.
3. Set the values in `ode.rsuUsername` and `ode.rsuPassword` in the file `jpo-ode-svcs/src/main/resources/application.properties` before the build or place a pre-configured `application.properties` file in the ODE working directory post-build (usually where `DOCKER_SHARED_VOLUME` points to).