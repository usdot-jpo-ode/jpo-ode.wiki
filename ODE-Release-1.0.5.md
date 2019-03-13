ODE version 1.0.5 is now available on GitHub. The following features are included in this release:
- ODE-1209 Fixed missing bsmSource metadata field
- ODE-944 Creates SDW Depositor microservice using the new SDW REST API
- ODE-1056 Modifying ODE to support both WebSocket interface or SDW Depositor microservice by configurable properties
- ODE-844 Fixed GitHub issue 264: New Content Type for TIMs desired by WYDOT
- ODE-994 Add the ODE version number to the Demo UI
- ODE-944 Added Situation Data Warehouse depositor submodule to the ODE
- ODE-1076 New values added for metadata.recordGeneratedBy: RSU, TMC_VIA_SAT, TMC_VIA_SNMP

You may pull from the jpo-ode-1.0.5 tag and deploy it to production using the following commands:
```
>	git checkout -B master origin/master
>	git pull --recurse-submodules 
>	git checkout tags/jpo-ode-1.0.5
>	git submodule update --recursive --init
```
To build and deploy, please use the following commands:
```
>	docker-compose down
>	docker-compose up --build -d
```
Please create an [issue](https://github.com/usdot-jpo-ode/jpo-ode/issues) in GitHub if you have encounter any issues with the build or functionality.
