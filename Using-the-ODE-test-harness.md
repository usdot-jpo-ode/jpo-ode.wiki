## Overview

The ODE test harness is an automated integration test suite. It requires an active, running ODE and works by uploading data to the ODE and listening to Kafka for output to validate.

## Setup

The test harness is included in the base ODE repository under the `qa/test-harness` folder.

Requirements:
* Running ODE
* Python 3
	- kafka library installed (`pip install kafka`)
* `DOCKER_HOST_IP` environment variable must be set (see [instructions here](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Docker-management#obtaining-docker_host_ip))

## ODE QA Architecture
ODE the [usdot-jpo-ode](https://github.com/usdot-jpo-ode) organization on 
GitHub contains the jpo-ode/qa/test-harness which is a python application designed 
to run a suite of tests in collaboration with a running ODE. 
The test-harness uses another repository within 
[usdot-jpo-ode](https://github.com/usdot-jpo-ode) that contains a 
[python library](https://github.com/usdot-jpo-ode/ode-output-validator-library) 
consisting of **_reusable_** the test cases and the test procedures. this 
[ode-output-validator-library library](https://github.com/usdot-jpo-ode/ode-output-validator-library) 
is also used within a 
[module](https://github.com/usdot-its-jpo-data-portal/canary-lambda) 
used by the DataHub program. 
[ode-output-validator-library](https://github.com/usdot-jpo-ode/ode-output-validator-library) 
can also be used by other test routines developed by other ODE data users and deployers. 
The following diagram illustrates the relationship between these modules.


![Test Modules Architecture](images/test-modules.png)

## Running

1. Navigate to the `test-harness` directory of the ODE using a system shell
2. Run the command `source ./install.sh`
3. Run the command `source ./full-test.sh`

## Validation

The test harness script includes a series of log statements and assertions. A successful test run will end with a `All tests have passed` at the end. Unsuccessful test runs will exit with messages indicating the failure.

For more details, please read the [ode-output-validator-library library](https://github.com/usdot-jpo-ode/ode-output-validator-library) documentation.

[Canary Lambda function](https://github.com/usdot-its-jpo-data-portal/canary-lambda), a DataHub early warning system also uses [ode-output-validator-library library](https://github.com/usdot-jpo-ode/ode-output-validator-library) to validate data received from Wyoming into the repository.