## Goal

Use the ORNL PPM module to test sanitization of BSMs.

## Procedure

1. Clone and build the ODE as per the instructions in the [README.md](README.md).
2. Clone the PPM repository in the same directory that you cloned the ODE repository so that jpo-ode and jpo-cvdp are both present in the same directory.

├─── repos

    ├───jpo-cvdp

    ├───jpo-ode

3. Create another directory (temp_dir) in the same location as the two repos for config file storage. 
4. Copy a properties file from the `config` directory of jpo-cvdp repository into the temporary directory created above. Rename the properties file `config.properties`
5. Copy a map file from the `data` directory of jpo-cvdp repository into the temporary repository created in step 3. Rename the map file `road_file.csv`.
6. Open the `config.properties` file step 4 in a text editor and set the property `privacy.filter.geofence.mapfile` to `/ppm_data/road_file.csv`.
7. Set `$DOCKER_HOST_IP` to the address of the Docker engine. [Instructions](https://github.com/usdot-jpo-ode/jpo-ode/blob/develop/docker/README.md#obtaining-docker_host_ip)
8. Set `$DOCKER_SHARED_VOLUME` to the full path of the directory created in step 3. 
9. Run `docker-compose up --build -d` to start the containers. Use `docker-compose ps` to ensure all four containers started correctly (status is `Up`).
10. Open the Web UI by navigating to `localhost:8080`. Upload a bsm file that contains records to be filtered. BSMs that have been filtered will appear under the "Filtered BSMs" section.
11. Return to the console running the ppm shell script and check to see that the script is capturing and filtering BSMs.

Note: if step 8 fails to create the ppm container, run `docker run -v $DOCKER_SHARED_VOLUME:/ppm-data -e DOCKER_HOST_IP=${DOCKER_HOST_IP}  -it jpoode_kafka:latest /bin/bash` and at the shell prompt type docker-test/ppm.sh to see what error is returned tot he console and correct the issue.
