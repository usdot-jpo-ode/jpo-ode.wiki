## Goal

Use the ORNL PPM module to test sanitization of BSMs.

## Procedure

1. Clone and build the ODE as per the instructions in the [README.md](README.md).
2. Clone the PPM repository in the same directory as the ODE repository.
3. Create another directory (temp_dir) in the same location as the two repos for config file storage. 
4. Copy the `config` folder from the PPM repository into the temporary repository created. 
5. Set `$DOCKER_HOST_IP` to the address of the Docker engine. [Instructions](https://github.com/usdot-jpo-ode/jpo-ode/blob/develop/docker/README.md#obtaining-docker_host_ip)
6. Set `$DOCKER_SHARED_VOLUME` to the full path of the directory created in step 3. 
7. Run `docker-compose up --build -d` to start the containers. Use `docker-compose ps` to ensure all four containers started correctly (status is `Up`).
8. Run `docker exec -it jpoode_ppm_1 bash` to enter the container. 
9. Navigate to `/cvdi-stream/docker-test` and then run the ppm script using `./ppm.sh`.
8. Open the Web UI by navigating to `localhost:8080`. Upload a bsm file that contains records to be filtered. BSMs that have been filtered will appear under the "Filtered BSMs" section.
9. Return to the console running the ppm shell script and check to see that the script is capturing and filtering BSMs.

Note: if step 7 fails to create the ppm container, run `docker run --rm -v $DOCKER_SHARED_VOLUME:/ppm-data -e DOCKER_HOST_IP=${DOCKER_HOST_IP}  -it jpoode_kafka:latest /bin/bash` 