## Overview

The ODE test harness is an automated integration test suite. It requires an active, running ODE and works by uploading data to the ODE and listening to Kafka for output to validate.

## Setup

The test harness is included in the base ODE repository under the `test-harness` folder.

Requirements:
- Running ODE
- Docker **(OR)** Python 3
- `DOCKER_HOST_IP` environment variable must be set (see [instructions here](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Docker-management#obtaining-docker_host_ip))

## Running

Using Docker:
1. Navigate to the `test-harness` directory of the ODE using a system shell
2. Execute the `run.sh` script

Using Python:
1. Navigate to the `test-harness` directory of the ODE using a system shell
2. Run the command `python main.py`

## Validation

The test harness script includes a series of log statements and assertions. A successful test run will end with a `All tests have passed` at the end. Unsuccessful test runs will exit with messages indicating the failure.