## Goal

Link the uploads directory on the user's computer to the corresponding folder inside the Docker container.

## Procedure

1. Before running the ODE, open the `docker-compose.yml` file and look for the `volumes:` tag under the ODE container definition. 
2. Add a new line under the `- ${DOCKER_SHARED_VOLUME}:/host_share` line containing your uploads folder path, colon, /home/uploads like so:
```
volumes:
  - ${DOCKER_SHARED_VOLUME}:/host_share
  - /User/Path/jpo-ode/uploads:/home/uploads
```
3. Run docker-compose commands to start the ODE.
4. File changes on the user's directory will now be mirrored in the Docker container directory.