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
- docker-compose stop jenkins         -- To stop the jenkins service
- docker-compose start jenkins        -- To Start the jenkins service
- docker-compose restart jenkins      -- To Restart the jenkins service
- docker-compose down                 -- To remove the service but keep in mind that the data we have copied in host will remain the same
- docker-compose up -d                -- To up and install containers and if we making up 2nd time and if volume is there then our container will remain 
                                         the same

***
# Getting Started with Jenkins
## Creating the first Job
- OK, in this video, we're going to create our first yapp, it's not going to be a huge yupp. 
- Is it going to be pretty simple because it's our first job in the future.
- We're going to do more interesting things.
- So to create a job, we can click here or create a new item.
- So let's click on the create new item and now we need to give it a name.
- So let's say that we want this job to be called my first job. So my first job.
- We're going to click on the freestyle project, which is a simple project, and we click, OK.
- After this, you are going to see this screen with all of these configuration. Don't worry.
- I know it could be like overwhelming or something, but it's pretty simple.
- So the first thing that we're going to do or a difference in that I want you to keep in mind is that a task is in Jenkins called a job.
- So you're probably going to see everywhere people using the concept of job in a job is nothing but a task, something that is going to be done.
- That's a job. So we're confident in here, a job or a task.
- But the concept in Jenkins is a job.
- Now follow the below steps to create a job.
  - Click on the create job or + New Item
  - Give the name of the job
  - Then go into the build environment and in build step select the execute shell
  - write the simple command 'echo "Hello World.." and click on the save.
  - Once it done click on the build now and our job will done
  - you can check in the build history > console output
- Keep note that this build will be run inside the container not on the host.

***
## Redirect your First Job's output
- To redirect the output in the file we need to write shell command as below:
   - echo "Current date and time is $(date)" > /tmp/info
- Here it will not print the output but it will create the file named info under /tmp folder under the container.

***
## Run the shell script from the jenkins
- As in the container we cannot able to use the vi because jenkins container has downloaded the software which it is going to use so there is not software installed like vi, nettools etc.
- So what we do it we will prepare one shell script on the docker host and then we will copy that script to container.
- So prepare one shell script which print the "Hello, Chirag Shah"
- In this we are going to use the positional arguments means the name we will give while running the script.
- So once script is ready copy it to the container with command: 'docker copy script.sh jenkins:/tmp/script.sh
- once it done login into the container and check that file is placed or not.
- Now in jenkins again go into the my-first-job > Configure > build environment
- Now in build steps write the command: /tmp/script.sh "chirag shah"
- Click on save and then click on build now 
- You can out script executed successfully it means it is taking the positional arguments which we are passing while running the script.

***
## Add Parameter to Job
- Now till now we are using variables in build step where we are passing the shell commands.
- Now what if you want  