## Goal

Parse and decode an RSU log file containing TIMs and IEEE metadata.

## Process

Start by running the application with at least the ODE, Kafka, and Zookeeper Docker containers.

0. Prepare to view the TIMs by either [creating a sample Kafka listener](https://github.com/usdot-jpo-ode/jpo-ode/blob/develop/jpo-ode-consumer-example/README.md) or by running `docker-compose logs -f ode` to view ODE log in realtime.

1. Upload an binary RSU log file of tims that has a prefix `rxMsg_` using the web UI at `localhost:8080` or by dropping the file into the shared `upload/bsmlog` folder. See [here](Link-host-directory-to-Docker-directory) for instructions to setup this shared folder. 

2. Verify the messages appear in Kafka by either viewing the logs or checking the sample Kafka listener. Here is the expected output from the Kafka listener:

![rx msg log](images/rxmsglog.png)