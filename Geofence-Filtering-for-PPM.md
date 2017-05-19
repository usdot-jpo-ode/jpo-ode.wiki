## Goals
The goal of this test is to verify that all the BSM data delivered is passed through the PPM filtering module. As the result of a successful upload, BSMs will be filtered accordingly through the PPM module and transmitted to a filtered Kafka topic for distribution. 

## Procedure
1. Run the ODE service through the docker installation and locally run the PPM through the installation instructions provided at the repo. https://github.com/usdot-jpo-ode/jpo-cvdp
2. Adjust the properties files with the PPM to filter the expected results for the geofence or other parameters.
3. Upload a BSM file into the web tool of the ODE.
4. If you are subscribed to the BSM messages, there will be an output of the raw BSM that was submitted.
5. The message will be filtered by the PPM, and if the file passes, the resulting filtered BSM will be available on the screen.
6. The output of the filtered parameters will also be available in the PPM console. 

[[images/PPM.png]]

[[images/PPM_console.png]]