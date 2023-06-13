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
- this command will the jenkins.
- Now check that jenkis container is in start state by command: 'docker ps'

![jenkins1](https://github.com/007chiragshah/Jenkins/assets/131476637/b90a92c1-383d-42ee-bb7e-0b5fc4744f5e)

- Now in linux run the the command; 'ifconfig ' and copy the IP from vxlan.calico: as shown in above image
- Now use this IP in browser with port 8080 as '10.1.255.128:8080'
- Now it will ask for the password.

![jenkins2](https://github.com/007chiragshah/Jenkins/assets/131476637/4bcf6195-8a7e-4ba7-9323-9a4862b644f0)

- run the command in linux terminal as 'docker logs f jenkins_container_id'
- Copy the id which is given below Please use the following password to proceed to installation. 
- 'ba1a9b5222154fd585b3ca514a8f9137' is in our case as you can see in the image.
- Click on the continue.

![jenkins3](https://github.com/007chiragshah/Jenkins/assets/131476637/8a65d307-245a-4d44-b5d7-8fefbc76e70c)

- When you click on the continue you will get the another window 'Customize Jenkins'.
- Select the option 'Install Suggested Plugins' and it will installed all the plugins.
- Once Plugins are installed it will ask to select the username, password, username and email and click on the continue.
- Once it done we have jenkins installed now we can play with jenkins.

### Troubleshooting Jenkins 
- Hey, there!
- There's a chance that your jenkins container won't come up. If you can't see your container by using docker ps, this will help! Otherwise,  
  you can just ignore it :D

- Issue:
  - docker ps doesn't show the running container.

- Debug:
  - docker ps -a shows the container with exit status.
  - docker logs jenkins shows a volume permission error.

Reason:
- Inside of the Jenkins container, there's a user named "jenkins" which has a Linux uid of 1000.
- You are mounting a docker volume to /var/jenkins_home which is the home directory of that user. If the directory doesn't have 1000   
  permissions, then the user won't be able to write/delete files, which causes the container to exit.

Resolution:
- Apply 1000 permissions to your jenkins-data folder, and then restart the container with below commands
   1. sudo chown 1000:1000 -R ~/jenkins-data 
   2. docker-compose up -d

***
## Local DNS for jenkins
- Now we will change the ip to dns locally.
- open the hosts file from path '/etc/'

![jenkins4](https://github.com/007chiragshah/Jenkins/assets/131476637/563dbcda-3b22-497f-92e4-d136c087e010)

- make the below entry as shown in the above image:
   10.1.255.128 jenkins.local
- now open the URL with name 'jenkins.local:8080'

***
## How to work with Jenkins and Docker
- docker-compose stop jenkins
- docker-compose start jenkins
- docker-compose restart jenkins
- docker-compose down
- docker-compose up -d