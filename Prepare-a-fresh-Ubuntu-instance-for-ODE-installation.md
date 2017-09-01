### Update apt
`sudo apt update`


### Install Maven and verify version
`sudo apt install maven`
`maven -version`


### Install docker
sudo apt install docker.io


### Install docker-compose
sudo -i      # enter sudo mode
curl -L https://github.com/docker/compose/releases/download/1.12.0/docker-compose-`uname -s`-`uname -m` > /usr/bin/docker-compose
exit           # exit sudo mode
sudo chmod +x /usr/bin/docker-compose


### Install oracle java 8
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
export JAVA_HOME=/usr/lib/jvm/java-8-oracle


### Start docker daemon
### must logout then log back in before doing this!
sudo service docker restart


### From here, follow the ODE install and build instructions in the [README](https://github.com/usdot-jpo-ode/jpo-ode#getting-started).

