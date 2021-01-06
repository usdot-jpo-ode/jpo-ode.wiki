## Goal
This document will walk the user through the process of setting up a local running version of the jpo-ode system with the ability to receive BSMs over UDP on port 46800 and be able to decode them as the ODE would decode any other BSM message.
It is recommended to run this on a Linux system, but it may be possible to run this on Windows or MacOS with changes that will not be defined within this document. To receive BSM messages over UDP, it is recommended to either have an RSU that is configured to forward BSM messages over UDP on IPv4 or another machine that can simulate an RSU doing this.

## RSU Setup
1. Setup RSU or alternate source of BSM forwarding over UDP on IPv4 to port 46800 on the Linux machine that will be running the ODE

## Local Environment Setup
1. Ensure port 46800 is not blocked on your firewall settings
-- Run this command to ensure it is not: `sudo ufw allow 46800`
2. Verify incoming UDP traffic on port 46800 with nc or tcpdump
-- Run this tcpdump command to verify incoming UDP traffic on port 46800: `tcpdump -i enp0s25 -n udp port 46800`

## Procedure
1. Get the latest code for ODE from the corresponding branch with the UDP supporting code. At the time of this writing, it would be the dev branch but it will eventually be available on the main/master branch.
2. Follow the instructions found on the jpo-ode repository README for setting up the ODE to launch and run on docker.
3. If you would like to change the port from 46800 to another port, you can change this in the docker-compose.yml on line 42. The number on the left of the colon is the host machine’s port and it should be pointing to a port that has incoming RSU traffic over UDP. The number on the right of the colon is the ODE docker container’s port that the host machine’s traffic will be redirected to. It is recommended to only change the port number on the left of the colon. You will need to restart the docker containers once this change has been made.
-- This is an example of the port being changed to expect UDP traffic to come in on port 5000 from the RSU: `- "5000:46800/udp"`
4. The UDP code will already be running shortly after a successful launch of the ODE containers
5. Open `http://localhost:8080` on an internet browser on the Linux machine running the ODE and scroll to the bottom of the page to the console. A steady stream of output should be displaying the now decoded BSM messages that the ODE is receiving over UDP IPv4.

### Image of what the console should look like: 
![ODE Console logs](images/RSU_to_ODE_browserconsole.png)
## Troubleshooting
1. Check if the Linux machine is receiving the UDP messages on port 46800 by using nc or tcpdump `sudo tcpdump -i enp0s25 -n udp port 46800`
2. Check if the ODE is receiving the UDP messages by taking a look at the docker container logs `sudo docker logs jpo-ode_ode_1 --tail 200`
3. Look at the same docker container logs to see if there are any errors occurring with the BSM JSON creation or decoding

### Image of the docker container logs in a good state:
![ODE Console logs](images/RSU_to_ODE_dockerlogs.PNG)

UDP code can be located at: jpo-ode/jpo-ode-svcs/src/main/java/us/dot/its/jpo/ode/udp/bsm/BsmReceiver.java