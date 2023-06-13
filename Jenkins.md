# Introduction and Installation

- So what is jenkins'?
- It's the leading opensource automation server.
- Well, for simplicity, we can say the jenkins' is purely an automation server, as you are reading.
- And what is an automation server? Of course, it works to automate everything that you want, anything you want.
- You can automate that we jenkins. 
- Of course, these days Jenkins' is being used a lot for a continuous integration and for continuous delivery.

***
## Build the Lab
- If windows then install the VM for linux with any iso and if it is MAC or linux then move forward to install docker

### Install Docker
- Install the docker from - https://docs.docker.com/engine/install/
- select the respective OS and perform the docker installation steps.

### Install Docker Compose
- Make sure you have installed docker compose if not then please run below URL to install docker compose
  - sudo curl -L "https://github.com/docker/compose/realeases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local  
    /bin/docker-compose
  - sudo chmod +x /usr/local/bin/docker-compose

### Install docker jenkins image
- Import the jenkins docker image with command: 'docker pull jenikns/jenkins'
- To know where docker is saving the files run command: 'docker info | grep -i root'

***
## Docker compose file for jenkins
- Create the directory: /home/jenkins/jenkins_data/jenkins_home
- Create docker-compose.yaml file for jenkins under /home/jenkins/jenkins_data/
- The data of the file will be as below:
- version: '3'                                -- It shows the version of docker_compose file
- service:                                    
-    jenkins:                                 -- Service name
-      container_name: jenkins                -- container name you want to keep
-      image: jenkins/jenkins                 -- Image which will be used to create container
-      ports:
-        - "8080:8080"                        -- Exposing the ports of container on host
-      volumes:
-        - $PWD/jenkis_home:/var/jenkins_home -- The data will be stored in docker host path $PWD/jenkis_home from container /var/jenkins_home
-      networks:
-        - net
- networks:
-   net:

***
## Docker container for Jenkins
- Before creating the container check if the user who is not root can write into the directory /home/jenkins_data/jenkins_home
- once it done, run the command: 'docker-compose up -d'
- this command will create the container

