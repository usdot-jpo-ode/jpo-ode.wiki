## Goal

Use the ORNL PPM module to test sanitization of BSMs.

## Procedure

1. Create a new directory called `repos`.
1. Clone and build the ODE into the `repos` as per the instructions in the [README.md](https://github.com/usdot-jpo-ode/jpo-ode/blob/develop/README.md).
2. Clone the PPM repository into the `repos` directory.
3. Create a directory in `repos` called ppm_data.
4. Copy a suitable properties file from the `config` directory of jpo-cvdp repository into the temporary directory created above. For this test, `test.all.on.properties` file was used. Rename the properties file `config.properties`.
5. Copy a map file from the `data` directory of jpo-cvdp repository into the temporary repository created in step 3. For this test, `I_80.edges` map file was used. Rename the map file `road_file.csv`.
3. At this point you directory structure should look like the following:
```
repos _
       |
       jpo-ode
       |
       jpo-cvdp
       |
       ppm_data _
                 |
                 config.properties
                 road_file.csv
```
6. Open the `config.properties` file from step 4 in a text editor and set the property `privacy.filter.geofence.mapfile` to `/ppm_data/road_file.csv`. Also adjust and set any other properties as needed to run the desired effect.
7. Set `$DOCKER_HOST_IP` to the address of the Docker engine. [Instructions](https://github.com/usdot-jpo-ode/jpo-ode/blob/develop/docker/README.md#obtaining-docker_host_ip)
8. Set `$DOCKER_SHARED_VOLUME` to the full path of the directory created in step 3. 
9. Run `docker-compose up --build -d` to start the containers. Use `docker-compose ps` to ensure all four containers started correctly (status is `Up`).
10. Open the Web UI by navigating to `localhost:8080`. Upload a bsm file that contains records to be filtered. BSMs that have been filtered will appear under the "Filtered BSMs" section.
11. Return to the console running the ppm shell script and check to see that the script is capturing and filtering BSMs.

Note: if step 8 fails to create the ppm container, run `docker run -v $DOCKER_SHARED_VOLUME:/ppm-data -e DOCKER_HOST_IP=${DOCKER_HOST_IP}  -it jpoode_kafka:latest /bin/bash` and at the shell prompt type `docker-test/ppm.sh` to see what error is returned tot he console and correct the issue.
