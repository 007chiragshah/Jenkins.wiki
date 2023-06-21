# Introduction and Installation

- So what is jenkins'?
- It's the leading opensource automation server.
- Well, for simplicity, we can say the jenkins' is purely an automation server, as you are reading.
- And what is an automation server? Of course, it works to automate everything that you want, anything you want.
- You can automate that we jenkins. 
- Of course, these days Jenkins' is being used a lot for a continuous integration and for continuous delivery.

***
## Why Jenkins?
- There is one software life cycle as below
   1. Plan 
   2. Code
   3. Build
   4. Test
   5. Release
   6. Deploy
   7. Operate
   8. Monitor

- This cycle means continue integration and delivery, which we can plan with the use of jenkins.

***
# Install Jenkins with Docker
- To install jenkis on system follow the link - https://www.jenkins.io/doc/book/installing/linux/

## Build the Lab with Docker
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
- docker-compose up -d                -- To up and install containers and if we making up 2nd time and if volume is there then our container 
                                          will remain the same

***
# Getting Started with Jenkins
## Creating the first Job
- OK, in this video, we're going to create our first Job, it's not going to be a huge yupp. 
- Is it going to be pretty simple because it's our first job in the future.
- We're going to do more interesting things.
- So to create a job, we can click create a new item.
- So let's click on the create new item and now we need to give it a name.
- So let's say that we want this job to be called my first job. So my first job.
- We're going to click on the freestyle project, which is a simple project, and we click, OK.
- After this, you are going to see this screen with all of these configuration. Don't worry.
- I know it could be like overwhelming or something, but it's pretty simple.
- So the first thing that we're going to do or a difference in that I want you to keep in mind is that a task is in Jenkins called a job.
- So you're probably going to see everywhere people using the concept of job in a job is nothing but a task, something that is going to be   
  done.
- That's a job. So we're confident in here, a job or a task.
- But the concept in Jenkins is a job.
- Now follow the below steps to create a job.
  - Click on the create job or + New Item
  - Give the name of the job
  - Then go into the build environment and in build step select the execute shell
  - write the simple command 'echo "Hello World.." and click on the apply & save.
  - Once it done click on the build now and our job will done
  - you can check in the build history > console output
- Keep note that this build will be run inside the container not on the host.
- So who is running the job ? at what path job is running ? 
- So in terminal we can run the command with user we are logged in and also knows the path so what about this ? so to know in current build 
  add the commands: 1. whoami 2. pwd ,Then run the job with build now
- So in the output you can see the jenkins is the user and the path is /var/lib/jenkins/workspace/Demo_first/
- So jenkis will create path for all the jobs at /var/lib/jenkins/workspace.
- Also we haven't create any user named jenkis but as we see the output it say jenkins user is running the job, so does it come? SO answer is 
  whenever you installed the jenkins it by default creating the user jenkins.
- So you can verify the same by passing the command 'touch sample.txt' in the job and build the job.
- Then it shows file is created but where so as said above by default jenkins is creating the files to its path /var/lib/jenkins/workspace
  /respective_job_name/ which is demo_first here.

***
## Redirect your First Job's output
- To redirect the output in the file we need to write shell command as below:
   - echo "Current date and time is $(date)" > /tmp/info
- Here it will not print the output but it will create the file named info under /tmp folder under the container.

***
## Dashboard & Search Panel
### Dashboard

![dashboard](https://github.com/007chiragshah/Jenkins/assets/131476637/03430058-56e1-443c-b88a-916747bcd05d)

- Understanding of each column in this dashboard
  1. s (status)    = Shows the current status of job
  2. w (weather)   = Shows the aggregated status of the job means the symbol is vary according to job result success/fail
  3. Name          = Shows the name of job
  4. Last Success  = Shows the time when build was last succedd
  5. Last Failure  = Shows the time when build was last falied
  6. Last Duration = Show the duration of build run

### Search
- You can manually go to search or with the help of the ctrl+k
- Now there are different use of search bar
  1. If you search the job name and if there is multiple job start with same name it will display all the jobs and you can click on the job 
  2. If you know the proper name of your job and in search if you mention the full name of the job it will redirect to that job directly
  3. then if you search jobname configure so it will directly take to configure page of that job
  4. If you search as jobname buildnumber then it will take you to that build
- So like this you can perform many operation and it will save from multiple clicks

- Also one note that always use the proper naming for the job let's say your project name is test then naming should be as
   - testproject-build
   - testproject-dev
   - testproject-dev-deploy
   - testproject-prod
   - testproject-prod-deploy
- So when we use view in future and if we want all the test project comes then we can easily get this and also helps in to search easily.

***
## Basic understanding of Configuration
- so for configuration we need to go to Dashboard > Manage Jenkins
- Here you can manage all the works related to the administrative tasks.
- So in Manage configuration you can see different configuration like 
  - system configuration for all the system related configuration
  - tools - Here you can configured the tools like maven, ansible,Git, JDk and we can get the tools as we installed the plugins
  - Plugin - We can add/remove different plugins
  - In security we can manage credentials, user, security access
- These all are comes with installed plugin and it can be vary based on plugin delete or install.
- If you go to the configuration > system then you can see all the info related to system like
   - Home directory - /var/lib/jenkis
   - System Message - if you write anything will be displayed on the dashboard, you can use this to give any critical notifications to user
   - # Executors - How many jobs can run at a time
   - Jenkins Location - Here you can find the URL of jenkins, email of sys admin etc ..
- So there are many tools and plugins are there which we learn in upcoming lactures

***
## Install Plugins
- So to install plugin goto the Manage jenkins > Plugin
- Search in available plugin for theme change which is simple theme
- Once it installed restart the jenkins.
- Now as we discussed we need to go in system configuration for any system related change.
- so go there and search for theme and here we need to mention the CSS url which we get from - http://afonsof.com/jenkins-material-theme/
- Now update same in system config and click on apply an save.
- you can see the theme is changed.

***
##  Create User
- Create one user by simply go to Manage jenkins > Manage User > create user
- Once user is created login with that user.
- Now you can see that this newly created user is also able to see all the jobs and can do all the things with jobs that admin user is doing
- Why that user can do anything as we haven't give any permissions, so the answer is when you go to the manage jenkins > security Authrization   
  you can see there is by default option is selected "Logged-in user can do anything"
- So because of this configuration this new user has all the access which admin user have.
- So how to prevent this will see in next lecture

***
## Install powerful security plugin
- So to prevent the issue which we faced in last video we need to install role based plugin so we can manage the user roles with this
- Install the plugin 'Role-based Authorization Strategy'.
- Goto the Manage Jenkins > Security > authoruzation
- In dropdown you will see the option 'Role-Based Stratagy'
- Select that option and click on the save.

***
## Create User Manually in Jenkins DB
![access_denied](https://github.com/007chiragshah/Jenkins/assets/131476637/9de9a601-3163-491c-8e6a-74e94bd626f5)

- now create one user and try to to login with that user.
- You will get an error while trying to login as "Access Denied, User is missing overall/read permission"
- As we have seen earlier that when we creates one user and then successfully login to jenkins and able to do all the things which admin user 
  can do but as of now we are getting an error, why?
- It is because we have installed the plugin 'role-Based stratagy'
- User cannot able to do anything by default until you explicitly assign any roles.
***
## Create Read Only role
![manage_roles](https://github.com/007chiragshah/Jenkins/assets/131476637/897a30aa-6941-4c9d-a835-7e8095207b67)

- Goto the Manage Jenkins > Manage and assign roles.
- Here you can see the admin user has all the access.
- Now give the name of role and click on the add role and select only read permission and then click on the save.
- So now one read only role is created.

***
## Assign Role to user
![assign_role](https://github.com/007chiragshah/Jenkins/assets/131476637/236fa623-e6e9-4091-b15a-4cecca684777)

- Goto the Manage Jenkins > Manage and assign roles > Assign roles
- Here add user name in User/group add and click on the add
- Now login with that user and you can see the error has gone.
- But that user is not able to see the any jobs that's because we have not assigned that to that user.

![job_read](https://github.com/007chiragshah/Jenkins/assets/131476637/c0ce86df-0361-450e-9636-577423f11db8)

- So go again to Manage Jenkins > Manage and assign roles > Manage roles
- Here in that we have click read in overall, same we need to select under job
- This will now shown in globale roles and for that user select the read-only role and click on the save.
- Now refresh the page of that user and now jobs are coming for that user.
- Now if user goes into any jobs he cannot do anything with the jobs as he has only read rights.

***
## Create Role to Execute jobs and assign it to user
- Here goto Manage Jenkins > Manage and assign roles > Manage roles
- Create new role as we did earlier and then in this role assign read in overall and from jobs assign build and read.
- Click on add role and then in assign this role to user as we did earlier.
- Now login with that user and go into any job which is created.
- You can see now build parameter button is comming and if you build that job its also running successfully.

***
## How to restrict jobs to user using project roles
- Now in project roles we can create the roles with patterns.
- So to do this goto the Manage Jenkins > Manage and assign roles > Manage roles
- Here create one role in global role which has only read rights for overall.

![project_role](https://github.com/007chiragshah/Jenkins/assets/131476637/8c1ac514-b998-4929-ba24-710b17ef5c9a)

- then in project roles need to create role so in role to add give role name and in pattern need to define pattern.
- Lets say i want to give rights of all the job which starts with ansible so i will give the role name as Ansible and in pattern i will  
  mention pattern as ansible-*, means all the jobs which will starts with ansible only these jobs user can see to whom we assign this role.
- Then once role created select read  rights for the job and click on the save.

![itemrole_assign](https://github.com/007chiragshah/Jenkins/assets/131476637/bdd1fafd-c8b6-4cf8-a0dc-f6a4af0fd3ed)

- Now go into the assign roles and in that in global role assign new global role to the user and then below you can see there is named item 
  role, in that create the user whom we want to give that ansible role lets say we will keep same user then assign the ansible role and click  
  on the save.

![ansible_job](https://github.com/007chiragshah/Jenkins/assets/131476637/48c7d635-a5f9-4279-9a0f-3ed8f7492611)

- Now login with that user and as you can see that user is only able to see the jobs which are starting with the ansible.

***
## Git and clean workspace
### Without Plugin
- Create one repo on the git and place some files.
- Then in jenkins create one job and go to build steps
- Run the command: 
     - ls
     - git clone https://github.com/007chiragshah/jenkins-testing.git
     - ls
     - cat README.md test.html
- Apply and Save
- build now > Check the console output and same verify in workspace in demo_three all the files got downloaded
- Once it done and then again if you click on the build now it will give you an error because it again tried to clone and try to create 
  directory but then it will get an error that directory is already created.
- So for that we need to clean the work space before build.
- to do so goto the job > configure > build environment > select option "delete workspace before build starts" > Apply and save
- Now click on build now again and now it will not give you an error.

### With Git plugin
- create one new job say demo-four
- Copy the clone url from git repo which we have just created
- We will clone that git repo url to our jenkins
- In jenkins goto the job > configure > general > Source code management > select the git > past the clone url 
- In branches to build we need to update to main as our branch is main then apply and save
- Now click on the build and check the console output you can see it succeed.
- Now it is succeed but where to find the cloned all the files
- So remember one thing that jenkins will store all the jobs and its activities to /var/jenkins_hone/workspace/
- So goto tha path on the console and go into your job folder and run command 'ls -la' it will list all the files and match those files with 
  the files on github of maven sample app. 
***
## Trigger build remotely
- As of now we are going into the job > configuration > then clicking on build now to build the job.
- But how we can do remotely?
- So first go to the job > configure > build trigger > select the option "Trigger builds remotely"
- Here give one authentication token let's say mysecrettoken and then use the url as given JENKINS_URL/job/demo_three/build?token=TOKEN_NAME 
  where replace the jenkins_url and token and then our build URL will be "http://jenkins.local:8080/job/demo_three/build?token=mysecrettoken"
- Run this url in browser and you see our job is run remotely.
- But here some issue when you run this URL on same web page where you are login to jenkins it will run but when you run this URL on other 
  browser where jenkins is not login then it will ask for the URL.
- So we will see how we can resolve this issue.
- To resolve this issue install the plugin say 'Build Authorization Token Root'
- Once it's installed we need to use the below URL to run the job- buildByToken/build?job=RevolutionTest&token=TacoTuesday
- UPdate that URL with job_name and  "http://jenkins.local:8080/buildByToken/build?job=demo_three&token=mysecrettoken" and now it will not ask   
  for the login, so we can use this URL in shell script to run job remotely.
- to run from terminal we need to use URL - curl http://jenkins.local:8080/buildByToken/build?job=demo_three\&token=mysecrettoken

***
## Tigger the jobs with shell script  with Crumb
### With No Parameters
- To do this we need to use the crumb which is work as token means first we need to generate crumb (token) and then we will use that token to run the build.
- so to generate the crumb use the below command:
   - crumb=$(curl -u "jenkins:1234" -s 'http://jenkins.local:8080/crumbIssuer/api/xml?xpath=concat(//crumbRequestField,":",//crumb)')
- Here,
     - We use the curl command
     - Then -u for user and we have given username and password
     - -s is used for silent
     - then we have used the jenkins url
     - After URL is the endpoint of the crum which will remain constant 
- then we need to use the below command to do the build for the job
   - curl -u "jenkins:1234" -H "$crumb" -X POST http://jenkins.local:8080/job/ENV/build?delay=0sec
- So the URL we will get by going to respective job > configure and then right click on the build and copy the link address.
- Put this 2 commands in shell script and run the script and you can check if job is build or not.

### With Paramter
- So in with parameter the crum url will remain the same.
- In other URL copy the link as said above but there we need to make some changes 
   - curl -u "jenkins:1234" -H "$crumb" -X POST http://jenkins.local:8080/job/ENV/buildWithParameters?MySQL_HOST=db_host&MySQL_USER=root&MySQL_PASS=1234
- Here changes are,
     1. use buildWithParameter? instead of build?
     2. then after ? pass the variable and its value. you can pass multiple variables with & seperated like var1=val1&var2=val2&var3=val3

***
## Build after other project are build (jenkins upstream and downstream)
- This means if we want to set that for example once job "demo_three" build done then my this job "demo_four" will run.
- This we can use for pipe lining the jobs to run one after another.
- So to do so create one job "demo_four" > configure > build trigger > select option "build after other projects are build"
- In that mentioned the project name means job after which you want to run this job automatically.
- Keep note that you can run this job "demo_four" directly by clicking on build now.
- There are other options are available which can easily understandable by their names such as : 
   - Trigger only if build is stable
   - Trigger even if the build is unstable
   - Trigger even if the build fails
   - Always trigger, even if the build is aborted
- So you can choose the option as per your need, we will select first one then click on apply & save
- Now run the job "demo_three" and see once demo_three will run, "demo_four will run automatically.
- To make any job unstable go into job > configure > build step > advance > mention exit code lets say 10 and same mention in shell > save


***
## Meet Jenkins cron - Learn how to execute job automatically
- by using this we can set the time on which our jobs will run automatically.
- So to do this goto the job which is ENV > configure > Build Triggers
- Here select the option build periodically and it will give you one text box in which you can specify the cronjob expression for time
- Lets say if you want to run the job at 1 PM every day then the expression will be 0 1 * * *

![cronjob](https://github.com/007chiragshah/Jenkins/assets/131476637/7bcafc7e-cef6-49b9-a2ce-dfb0268e39b6)

- When you use this expression it will give you the warning "Spread load evenly by using ‘H 1 * * *’ rather than ‘0 1 * * *’".
- Here, H stands for Hash To allow periodically scheduled tasks to produce even load on the system, the symbol H (for “hash”) should be used wherever 
  possible. For example, using 0 0 * * * for a dozen daily jobs will cause a large spike at midnight. In contrast, using H H * * * would still execute 
  each job once a day, but not all at the same time, better using limited resources.
- So if you are not running so  many jobs at a time then its fine to use  or else you can use the H.
- In our example we will run the job every minute to check if job will runniing automatically after every minute or not.

![cron_out](https://github.com/007chiragshah/Jenkins/assets/131476637/16cfecd1-4043-4d4b-9eb4-c467ab4ba193)

- As seen our job is runs automatically as you can see in the image it is showing as 'Started by timer'

***
## Poll SCM
- Poll SCM is used to trigger the job if any thing change commited in source code management which is git in our case.
- So to do so select the job > cofiguration > build trigger > select the Poll SCM
- HEre first mention the cron time after how much time it will going to check suppose we configured as * * * * * means it will check after 
  every 1 min and if any new commit is done on mentioned repo the build will run otherwise not
- So configured the cron for 1 minute and it will monitor very minute for the clone URL which is configured.
- first time it will come but after then until we did not make any changes it will not get trigger.

***
##  Global Environment variable in Jenkins
- Please refer to link - https://wiki.jenkins.io/display/JENKINS/Building+a+software+project
- Here you will find all the environment Variable with its description and all these variables will be availabe for all the jobs we are 
  running.

![global_env](https://github.com/007chiragshah/Jenkins/assets/131476637/ac21661f-78e5-47fc-862f-8608b6f7d258)

- So for example create a new job named ENV and do the build steps as below:
- Here we have 3 global environment and now when we click on the build we can see the output as below

![output](https://github.com/007chiragshah/Jenkins/assets/131476637/6659b1e4-6ca9-4e76-92ae-6992d9f1c4b7)

***
## Create your own custom globale env variable
![global](https://github.com/007chiragshah/Jenkins/assets/131476637/742bbcb6-a25e-4e43-bf68-1a35aca5926d)

- To create this go to the Manage Jenkins > Configure System > Global Properties
- In this check mark the Environment Variables and then you can create the as many variable as you want by clicking on add.
- We can use this as we have used the deault global variable in previous section.

***
## jenkins Parameterised
### Add Parameter to Job
- Now till now we are using variables in build step where we are passing the shell commands.
- Now what if you want to use the set parameter from jenkins so we can use that parameters as variables while passing the shell commands.
- For that follow the below steps:
   - Go to the My-first-Job > Configure > General > Tik mark the 'This Project is parameterized?'
   - Select the dropdown of Add Paramter
   - Here you will find the multiple parameters to be used so for our case we will select the string parameter
   - Then you will need to give the name of the parameter then Default value of the parameter
   - If you want to add another parameter click on add parameter again or else you can click on the save.
- Now go to the My-first-Job > Configure > Build Environment and write the commands in build steps with the parameter names we have created.
- Now when you going to build that you will see an option as build with parameter instead of only build.
- Click on that and it will show you the parameter along with its value which you have created.
- You can change value  before click on the build or directly you can click on build if values are proper
- Then check the console output and we will see the values are in the output which we have defined in the jenkins parameter.

### List Parameter with Script
![choic](https://github.com/007chiragshah/Jenkins/assets/131476637/cc7cfcb4-5947-49cd-9f6b-5cd9acd8da9f)

- It is the same procedure as mentioned above with only difference from selecting the parameter.
- Here now we will select the choice parameter.
- Then give the name of parameter name and in value enter the multiple values according to requirements, for example i have given the name of   
  parameter as Subject and in values i have added the maths,english,ss etc as shown in the image.
- Then click on the save.
- Kindly note that we can use the multiple parameters at a time, so here we are also using string parameter with choice.
- Now in build step  mention this parameter name as a variable while passing the shell command and then click on build with parameter.
- Here we can see there is a dropdown coming for the choice parameter so we can select the value accordingly before clicking on the build.
- click on the build and check the output.

###  Basic logic with boolean parameter
![boolean](https://github.com/007chiragshah/Jenkins/assets/131476637/e4581cc1-cb18-4ac2-98af-3d047005e3bd)

- So now we will use the boolean parameter.
- In boolean parameter as you can see we are getting the option for name and then instead of value we are getting one check box.
- So when we mark that checkbox it will considered as true or else false.
- It means if we mark default then we can use this variable in script as if it is true then print the result else give an error and same you   
  can do vice versa.
- So we will keep it as default true.

![script](https://github.com/007chiragshah/Jenkins/assets/131476637/35395e79-cbb8-42f6-9bdd-408706abecb2)

- Now on docker host make the changes in script as shown in the image.
- So as you can see in the image when show is passed as true it is giving output and when it is false it is giving error message.
- Here we have manually passed true and false as we are checking on linux instance but in jenkins we will pass the show variable
- Now go into the build steps and write the command: /tmp/script.sh $First_Name $Last_Name $SHOW
- Keep note that all 3 positional parameters are jenkins paramete 1st is string, 2nd is choice, and 3rd is boolean
- Now click on build with parameter and here you can make the change in value and for boolean we can mark and unmark the checkbox if we want.
- So for checkbox we can try first with check and 2nd time with uncheck then check the output.

***
## Time Out
- Now if we are running some jobs and we want to set that this job should be run till 5 min only if it takes more time than that then this job 
  should get aborted.
- Then to do so goto the Job > Configure > Build Environment > select option "Abort the build if it stuck"
- Then configure the time, min 3 min > then select the action and click and save.

***
## Time Stamp
- We can add the time stamp to the console output, as of now there is not time is showing in the console output.
- To do so goto the job > configure > build environment > select the option "add timestamp to the console output"
- Save and apply
- Now run the build and you can see the output with the time stamp

***
## Enable/Disable job
- We can enable/disable the jobs in jobs it self.
- When you go into the job at right hand side you will see the option for the disable and once you disable the job the build option will be removed.
- And once you enable the job build option will start appearing.

***
## Build a job concurrent or parallel
- As of now when we click on the build option 2 3 times on same time then at a time only 1 build will run rest will go in queue(pending).
- Once the running job get completed after then only other job will start running.
- But now what we want is to run multiple jobs parallel
- So to do that go into the job > configure > general > select the option "Execute concurrent builds if necessary" > apply and SAve
- Now if you click on the build 2 3 times, 2 jobs will run parallel it is because remember we have configured 2 in "# of executors"

***
## Retry Count
- As of now what happening is whenever we getting an error the job is getting failed instant.
- But there might be some reasons like connctivity issues in that case we want that if first time we get an error it will check again after sometime and after certain check if still we are getting an error then it will failed the job
- So to do this we need to go into jobs > configuration > general > advance > select retry count option > mention the retry counts > apply & save. 
- Now run the job with incorrect code and see it will try again and again till the counts you have provided withing the 10 second of inr=terval.
- Means if you have provided retry count 3  it and if job get failed after 10 second it will check again and again if it failed then again it will check 
  after 10 second and still if it is failed then it makes the job failed.

***
## Throttle build
- If we have need that our build can run only for 3 times a day or hour or min then we can set this.
- There will be option for second, minute, hour, day, week, month, and year so we can use this option and can set the count.
- To do so you can go into the job > configuration > general > select option throttle build
- When you select the count and period then it will calculate the average run time between builds for example if you select count 3 and period 1 minute 
  then there will be average time between 2 build run is 20 sec.
- so it will change according to count and period selected.

***
## Custom Workspace
- By default jenkins workspace is /var/lib/jenkins/workspace
- So whenever you create any job will be saved in this workspace and the files related to that will be stored in this workspace/job_folder/
- Now if you have requirement to store perticular job's data to custom workspace than we can set the custom work space.
- So to do goto the job > configure > general > advance > select option 'custom work space' > provide the path > apply and save.
- Now once it set then run job to create one file under one folder and then build the job
- once job is build go to the terminal and check over that workspace.

***
## Change display name and project name
- So to change the job name in dashboard go to the job > configure > general > advance > select option change display name.
- Provide the name you want to give and then click on apply and save
- Now when you go to the dashboard you can see the new name will be displayed in the dashboard but the project name will be older one.
- So to change the project name goto the job and in left hand side where build, configure etc option available in that column at last you will see the 
  rename option, so from there you can change the job's project name.
- And if you want to delete any job from same place you can find the Delete option just above the rename option, click on that and your job will get 
  deleted.

***
## block build when upstream/downstream project is running
- Upstream means parent project and downstream means child project
- So as we have learned before we can trigger the job by other job so the job which is triggering other job will called parent job and the job to which 
  it is triggering is called child job.
- So now technically when we do the triggering then once parent job is done only then child job will start building but during the parent job running we 
  can also build the child job manually so it is also start building parallelly and vice versa.
- So to avoid this we can enable the option block build when downsteam project is building in parent job and block build when upstream project is 
  building. 
- So once we make this configuration in both the build respectively then while parent job is running if we build the child job manually it will go into 
  the pending state until parent job building is done and same is true for the child job.

***
## Run the shell script from the jenkins
- As in the container we cannot able to use the vi because jenkins container has downloaded the software which it is going to use so there is 
  not software installed like vi, nettools etc.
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
# Jenkins & Docker
## Docker + Jenkins + SSH - 1
- Now what if you want to execute the jobs in remote machine So far we've been executing the scripts locally, which means that everything is 
  being executed on our jenkins' container but what happens if we have a remote machine and we want to execute these jobs that we have  
  created?
- For example, you have a server 1 and a server 2 and a server 2 is a remote machine.
- The only way that you have to connect to that server is by using is a ssh and you want to run some Jobs. How do you do this?
- So to do this, you have two options.
  1. Create another virtual machine as your remote host and then you can simply connect Jenkins to your virtual machine, a different one.
  2. Create another container with ssh
- So, for example, in this case, we have one container, which is the jenkins' container. 
- You could assume this as a pretty small virtual machine and now what we're going to do is to create another container, which is going to be 
  create another small or tiny virtual machine. This is not a virtual machine in that container, but we're going to create another container, 
  which is going to have and it's a SSH Service so we can connect from the jenkins' container to the new container that we're going to create.
- The main part of it is that you can create this in the same rippling machine without the need of creating a new virtual machine.
- So, OK, the first thing that we need to do is to create a folder to save the fact that we're going to create for this little project.
- So let's say that I'm going to create a small container using CentOS seven.
- So we will create the directory as centOS and then will move to that directory.
- And to create a service or a container, you need an image as we have downloaded the jenkins image for jenkins container.
- OK, now we're going to create our own image using a docker file.
- So in this way, we can easily create images and then create a container from that image.
- But before creating the file we need to create one key for ssh that we will use in docker file to create the ssh container.
- Create key with command: 'ssh-keygen -f Key_name' and then press enter and as now do not give the password
- Now we will create the file as shown in below docker file to build an  image

![centos](https://github.com/007chiragshah/Jenkins/assets/131476637/980fd956-2253-4ebc-acb7-b66f6b81589d)

- so as you can see we have prepared one docker file to build an image.
- Now open the docker-compose.yaml file which we have used to create the jenkins container.
- now here we need to add the second service as shown in the below image we have added the remote-host.

![jenkins6](https://github.com/007chiragshah/Jenkins/assets/131476637/12072e8e-fe46-47af-9d5c-6445236cbf51)

- Now run the 'docker-compose up -d' command to create the container from remote-host image.
- Now you can see our container is created .
- Now login to jenkins container and do the ssh to the remote host container with command: 'ssh remote_user@remote-host'
- It will ask for the password, provide the password "1234" which we have set in the image file.
- Now you are on the remote-host server.
- Exit from that and now copy the key file from docker host to jenkins container.
- Now run the command from jenkins container as: 'ssh -i key_name remote_user@remote-host'
- This time it will not ask for the password as we are using the ssh key file.

***
## How to Install jenkins plugin ?
- To install the plugin go into dashboard > Manage Jenkins > Plugins.
- Here you have list of Installed Plugins, Available Plugins, and updates for installed plugins
- go into the available plugin and search for the ssh plugin which is not installed, you can same verify by searching in the installed plugins
- Now select that plugin and you will option 'install without restart and download and install after restart.
- So chose the option and once it installed same verify in installed plugins.

***
## Integrate Docker SSH with Jenkins
- first need to add the credentials for ssh
- Go into  dashboard > Manage Jenkins > credentials > system > global credentials > Add credntials
- In kind we can see many options but we will select 'ssh username with private key' option as we are adding ssh connection for ssh host.
- Then provide the Id, username and in private key select the option enter directly > in key click on Add
- It will give you the another screen so enter the key value which we have create at the time of remote host container creation.
- enter the whole key and then in prephase enter the password which you have create while creating the key and if you haven't created any 
  password then keep it blank and click on the save.
- Now go to Dashboard > Manage Jenkins > system > SSH remote hosts
- Here enter the host name same as we have give the container name which is 'remote-host' in our case.
- Enter the port 22 which is default port used by the ssh.

![ssh](https://github.com/007chiragshah/Jenkins/assets/131476637/562e84f2-525f-4e61-973d-ba59883683ad)

- in credential select the credentials which we have created  and then check the connection.
- Here as you see we are getting successful connection then click on save.

***
## Jenkins job on remote host
- now create new item say 'remote-host'.
- Now go into Dashboard > remote-host > configuration > build environment > build steps
- Now here select the option as Execute shell script on remote host using ssh.
- You can see ssh site coming automatically from the ssh which we have set in previous task.
- Now add the command and redirect the output into the file
- Once it done click on the build now and once build run check the output.
- We can see it ran successfully and you can same verify by going into the remote container to path /tmp, you can see the file named 'info' is 
  created.

***
# Jenkins with AWS
## Create MySQL server on Docker
- To do this update the docker compose file and add the mysql service as below
  
![mysql](https://github.com/007chiragshah/Jenkins/assets/131476637/edf6f03a-11dc-4390-9811-171e0dd7ed49)

- Once it done save the file and run the command: docker-compose up -d
- Once container created login into the container and run the command 'mysql -u root -p'
- It will ask for the password so enter "1234" and you will be login to mysql

***
## Install Mysql client and AWS client
- So we have already created the remote host.
- login into the remote host and try to access aws and mysql by running command: mysql and aws for respective tools.
- It will give you an error as we have not installed the AWS and mysql on the remote host.
- So to do this we need to update the Docker file that we have created for the image creatin of the remote host.
- So add the below content in that file that will help to install the mysql cli and AWS cli.

![sql_aws_cli](https://github.com/007chiragshah/Jenkins/assets/131476637/1c7b2303-1430-4582-b419-94b2d173b4db)

- Once file updated then again run the 'docker-compose build' command to rebuild the image and then run the 'docker compose up -d' command to   
  regenerate the container to affect the changes that we have made in the image.

***
## Create MySQL DB
- Login to mysql container and create the simple database with following queries.
  1. create database testdb;
  2. create table info (first_name varchar(20), last_name varchar(20), age varchar(2));
  3. insert into info values ('chirag', 'shah', 27);
  4. select * from info;

***
## Create AWS S3 bucket
- Login to AWS amazone console
- Go to the service s3 and create one bucket.

***
## Create IAM role
- Login to AWS amazone console
- Go to the service IAM and create one AWS cli user with s3 full access
- Download the access_key_id and access_key

***
## Take manually backup to s3 bucket
![backup](https://github.com/007chiragshah/Jenkins/assets/131476637/c16f15d2-6ebf-435e-bb55-0bdb4292c410)

- login into the remote host.
- take the backup of mysql db that we just created in above section with below command:
  - mysqldump -u root -h db_host -p testdb > /tmp/db.sql
- Once backup is done then we need to export the environment variables for s3 aws cli user as below with out downloaded access key ID and 
  access key (also you can refer the doc of AWS - https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html )
  - export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
  - export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
- We are running above commands so now whenever we need to run the command with this CLI user we no need to mention the keys again.
- Now run the below command to copy the db backup from remote_host to s3 bucket
  - aws s3 cp db.sql s3://my-first-jenkins-sql/db.sql
- Once it done same varify on the s# bucket.

***
## Make DB backup automate with shell script
- Create one shell script to take db back and update it to s3 bucket.
- You can create the shell script as shown in below image:

![shell](https://github.com/007chiragshah/Jenkins/assets/131476637/12728df3-9f01-4b5f-98db-67eba7dec98e)

- As you see in the script for sensitive data we have used the positional arguments so we need to provide it while running the script.

![shell_aws](https://github.com/007chiragshah/Jenkins/assets/131476637/44b25a54-9c4f-4d86-bde6-bbcf01d84df6)

- So once script is ready run the script with all the arguments and if script is run successfully you will have the success output.
- You can same verify bu running the 'ls' command in /tmp folder and also check in s3 bucket that db backup is available or not.

***
## Manage Sensitive information in jenkins (keys, password)
- We can use the jenkins different paramters to manage the sensitive data 
- to save the password with secret go to the path Dashboard > Manage jenkins > credentials > System > global 
- Here choose the option from dropdown for "Secret text"
- In secret mention the password say i want to store mysql password which is 1234 so i will enter 1234.
- In Id you can enter the name say "MYSQL_PASSWORD".
- same we will create for AWS secret key.
- Now out password and key is safe you can verify the same by selecting the password or key which we have created and then click on the update
- You can see that there is a long ********** is showing means our key or password is safe now.

***
## Create jenkins job to upoad DB to AWS
- Now create the new project to update the DB to the AWS.
- now go into the that job and first we will create all the jenkins parameter which we are going to use while creating the job.
- First we create the string parameter as we have created earlier for bucker name, db user, db host and db name.
- So it will be same as we have learned earlier.
- Now need to create variable for MySQL password and AWS secret key.
- So for that from dropdown select the "credential Paramter"
- Then give the name as AWS_KEY, then in credential type select the "secret text" which we have already created in credentials.
- So in default value you will get the drop dwon for AWS_SECRET_KEY and MYSQL_PASSWORD so select the AWS file as we are doing for it.
- Same way create the parameter for MySQL Password.
- So once all the paramter are created now go to the build steps path and select the option from drop down "Execute shell script on remote  
  host using ssh"
- Then we will get the ssh site automatically as we have already created ssh service under system configuration.

![build](https://github.com/007chiragshah/Jenkins/assets/131476637/ff2ed7f9-5a6f-4ff0-af0f-3e4652584123)

- Then enter the below command in command field.
  - /tmp/script.sh $MYSQL_HOST $MYSQL_PASSWORD #DAABASE_NAME $AWS_KEY $AWS_BUCKET_NAME
- Then click  on the save and then click on build with parameter
- HEre you can change the paramter but as of now we have set the default value correctly so click on the build.
- Now check the console output and see our backup is done

![consol_op](https://github.com/007chiragshah/Jenkins/assets/131476637/c12a64c9-b99e-4166-8f4e-49a458c65f9e)

***
## Persist the script on the remote host
- As we already know that once the container got deleted the data inside the container will also get deleted.
- So for example if the container inside which we have created the script got deleted the script will also get deleted.
- So to persist the script we will use the volumes same we have used in jenkins and SQL container.
- So update the docker-compose file for remote_host service and add the volume section as shown in the below image 

![volume](https://github.com/007chiragshah/Jenkins/assets/131476637/49c9564c-8495-463a-aa83-18626fcb3f9f)

- Here we have mount vice-versa means from docker host to container so whenever this container created this script will be always there.
- Once it done run the command 'docker compose up -d' command for recreating the container.

***
## Reuse job to upload diffent DB's to different bucket
![anotherdbback](https://github.com/007chiragshah/Jenkins/assets/131476637/470ffcd3-aa1e-4057-8613-ffcd84cac78f)

- As you know that we can able to change the values of the jenkins parameter before the build.
- So if we have another dabatase say name test2 and want to take backup of this db with the same job.
- So to do this click on the build with paramater inside the job for backup which we created and then change the db name from testdb to test2  
  and then click on the build so it will take the backup of test2.


***
# Jenkins with Ansible
## Install Ansible
- for this we need to create the docker file to build the ansible image.
- Then we need to update the docker-compose file to replace the jenkins image with jenkins-ansible image and need to recreate the jenkins 
  container to use the jenkins-ansible image instead of jenkins/jenkins image.
- So first create one directory named jenkins-ansible under /home/jenkins/jenkins_data/
- Go into the directory jenkins-ansible and at that place create the Dockerfile as showing in the below image

![ansible_image](https://github.com/007chiragshah/Jenkins/assets/131476637/f49cd877-478f-40f8-8806-5f4e6b264b28)

- Also then update the docker-compose.yaml file to recreate the jenkins container as below

![jenkins_docker](https://github.com/007chiragshah/Jenkins/assets/131476637/0365d682-3b8d-4c55-b790-b5d9218d0c64)

- Then run the 'docker-compose build' command and then 'docker-compose up -d' command
- Then check the status of the container
- now login into the that container and run the 'ansible' command.

***
## Make SSH key permanent for jenkins
- As you know already we have map the container directory with the host directory.
- The jenkins container directory is /var/jenkins_home/ and the host directory is /home/jenkins/jenkins_data/jenkins_home
- so this means if we create any files in container directory it will automatically get create in host directory and vice versa.
- So we will create one directory named ansible inside the jenkins_home on docker host and then copy the remote-key of remote host to this 
  path so it will be automatically saved in container.

***
## First Ansible Inventory
![ansible_host](https://github.com/007chiragshah/Jenkins/assets/131476637/44ecae99-5d4b-43dd-b0ef-ebdf2b2345ef)

[all:vars] -- This means it all variables
ansible_connection = ssh  --This means we will do the connection via ssh
[test]  --This will create one group say if we want to do connection for production will give the name as production, same for development
          here we have give the test name
- Now the last line means for the test environment ansible_host, ansible_user,ansible_private_key all same as remote host.
- so ansible is able to ping the remote host after this configuration.
- Then save the file and now we will test the ansible connection with below command.
   - ansible -i hosts -m ping test1   
- Here -m is stands for model and once you run the above command you will get the output as shown in the below image

![ansible_ping](https://github.com/007chiragshah/Jenkins/assets/131476637/ec88e638-d878-4268-8a5f-add6519b7cea)

***
## Create first ansible Playbook
- To create file we need to go to docker host as vi will not be supported for container

![ansible_playbook](https://github.com/007chiragshah/Jenkins/assets/131476637/2d08546d-502e-4772-85ea-f004758eb4ba)

- create the yaml file for playbook as shown in image.
- Here in hosts we need to select test1, which is ansible host who is using remote host in backend.
- in  tasks we need to define task we need to perform, here we will create the task which will run hello workd command and output will be stored in the 
  /tmp/ansible_file. Keep not that shell is used to run the linux command, it is quite similar to bash.
- Save the file and now login to the jenkins container.

![ansible_playbook_run](https://github.com/007chiragshah/Jenkins/assets/131476637/3649c7f1-f879-48bc-90bf-1ae49aceb648)

- Run the command: 'ansible-playbook -i hosts play,yaml'
- And you will get the output as shown in the figure.

***
## Integrate ansible and jenkins (ansible plugin)
- Go into the dashboard > Manage jenkins > plugins
- Install the ansible Plugin

***
## execute ansible Playbook from Jenkins job
- Create the new job, lets say ansible
- now goto the configure > build steps > select the option 'Invoke ansible Playbook'
- Here in file playbook path provide the path of playboook where we have create the playbook which is '/var/jenkins_home/ansible/play.yaml' in this case.
- And in invetory select the file or host path
- HEre mention the path where host file is located which is '/var/jenkins_home/ansible/hosts' in this case.
- once it done click on the save.
- Click on the build function and check the console output.
- you will see the exact output as we have seen on the jenkins container.

***
## Power up add parameter to jenkins and ansible
- For this first we modify the playbook and add the ansible variable as shown in the image
- In ansible we are defining the variable as {{ MSG }} syntax.
- Now To add the paramter we will follow the same process in ansible job.
- go into the configure > general and create one string parameter with name ansible msg and keep default value as "Hello World"
- Now in build steps click on the advance > extra variables
- Here we will keep the same name as we have keep in playbook which is MSG
- and in its value we will use the name of string parameter which is ANSIBLE_MSG, which is similar we are using earlier in shell commands.
- now click on the save and click on build and check the console output.
- Keep note that you can change the value before click on the build.

***
## Colorized playbook output
- Install the ansicolor pluging
- Once its installed go into the ansible > configuration > build environment > Choose option color ansi playbook output
- Then go into the build steps > advance > select colorized stdout
- Now click on the save and build again and check the output
- We will get the colorful output

***































































***
## Create first jenkins pipeline
- There are 3 methods for pipe lining, so we start with the basic one which is build pipeline.
- Install the plugin named build pipe-line
- Then create 2 jobs which will be our 2 dummy project say one is project-test-build and other is project-test-deploy
- Now we will configured that project test deploy will automatically run once project test build is completed and its stable
- then we configure the view to see build in pipeline by going to dashboard > view > select view build pipeline
- first give the  view name lets say project 1.
- our view will be in parent/child format as you can see we need to select the option for upstream/downstream project
- Select the pipeline flow in that we will select the initial job which will be project-test-build as we have configured it as parent job and once it 
  done child job will start building, 
- Then click on apply and save

![pipeline_view](https://github.com/007chiragshah/Jenkins/assets/131476637/8a7e8d10-f07b-44b8-b718-201ac0ebe3bc)

- so once view configured we can see our pipeline as shown in the image.
- Now click on the run and as job build is getting completed the color of project will be turned out as green.

![pipeline_completed](https://github.com/007chiragshah/Jenkins/assets/131476637/13b08b8e-fea4-4927-adad-91e017987b2d)

- So this way we have configured the simple basic pipeline.

***
## Continuous Delivery/ Continuous Deployment
### Continuous Deployment
- In this pipeline we do not need to give manually approval while the time of deploying the code on production environment, in this code will be deployed 
  on production environment automatically if the build is tested successfully.
- So for this create 3 projects: 1. Project-build-test, 2. project-build-deploy, and 3. project-build-prod
- So in first project will configured post build > select the option "build other project" and in that we will select project-build-deploy
- So it if our project-build-test job successfully only then project-build-deploy will run automatically
- Same configuration will do in project-build-deploy and in that we will select the project project-build-prod
- so first build done successfully then our build will run on the prod.
- This way we will achieve the continuous deployment.

### Continuous Delivery
![c_delivery](https://github.com/007chiragshah/Jenkins/assets/131476637/78ee6c72-5cba-4818-9aae-d9f43370dbd5)

- In this pipeline build will run automatically and deployed on test environment but at the time of deploy build on prod we need to give the manual 
  approval even though out build run successfully on test environment.
- So in this we will use the 3 same project but only difference is in project-build-deploy in post build step we will select the option "build other 
  project (manual steps).
- So the first two project which will run on test will automatically but the project project-build-prod will not run automatically even though first two 
  build successfully, as it is waiting for the manual approval.
- So as you can see in the image it will not run and we need to click on the trigger which shown at bottom right side of that KPI card and once we click 
  on the trigger this job will run.

### Parallel jobs in jenkins pipeline
- So now what if we want once our job 1 which is project-build-test is done then our 2 jobes one which is already there project-build-deploy and other 
  which is project-build-code-test run parallel.
- So to do so we will create new job say project-build-code-tes.
- Then in project-build-test > post build steps, we have mentioned one job which is project-build-deploy so at same place we will mention our new job 
  which we want to run parellel to this which is project-build-code-test by comma seperated.
- Then go into the pipeline and run the pipeline.

***
## DEploy WAR to tomcat server (Manual Steps)
- So here we will plane first how we will create the pipeline
   - Unit Test (mvn test) --> Build (mvn install) --> deploy on test server --> deploy on prod server
- Once unit test and build will completed it will generate the war file, which we will use to deploy on test and prod server.
- So perform below steps for manual debug:
  1. Clone your project from git to local system with git clone command
  2. Test the code with maven command which is the tool for java, if it is not installed on your system install this with 'sudo apt-get install maven'
  3. Once MAven is installed, run the test with command 'mvn test' but make sure you running this command from the directory where pom.xml file is 
     present, as it will run all the test cases mentioned in the pod.xml.
  4. Once testing is done it will create the target folder
  5. Now run the 'mvn install' command which will generate the war file of your project under the target folder
  6. copy that war file to /tmp folder
  7. Now we want to deploy this war file to tomcat server
  8. so as of now install the tomacat server on local machine with the help of the command: 'sudo apt-get install tomcat9'
  9. Once its installed verify it by running the your_system_ip:8080 on browser as tomcat by default runs on the port 8080
 10. We have 2 ways to deploy war file on the tomcat server: 1. with CLI, and 2. through UI
     1. With CLI:
        - Now goto the path /var/lib/tomcat9/webapps --This path might be different on the different OS, this is for ubuntu
        - Now copy the war file from /tmp/ to here with name app.war
        - once it copied you can see the folder with the same name 'app' got created.
        - Now if you access the URL 'your_system_ip:8080/app' you can able to see the output of the war file
        - And once you remove the war file then the folder with name app will also get removed.
     
     2. With UI:
         - As we have verify tomcat on browser on that it will show you to install the tomcat9-admin so install it on local system
         - On same page there is a link for the web application so click on that and it will ask you for the username and password.
         - but we don't know the username and password so enter any randome username and password it will throw the error
    
           ![tomcat_browser](https://github.com/007chiragshah/Jenkins/assets/131476637/c21050bb-73a3-4e3f-bc4b-eafcf132ce0d)

         - On that error page it will ask you add these 2 lines into config page which is at /etc/tomcat9/tomcat-user.xml
         - Enter those 2 lines in this at the bottom and update the username and password
         - Restart the tomcat9 service to take in effect of the change
         - Reload that webapp page and it will again ask you for the username and password and provide the same and click on the sign in
         - Once you login it will show you once web page and in that in war section you can simply upload the war file and click on the deploy
         - Once it installed then there is one path will be added with app name at starting of the page
         - When you click on that path it will give you the output of the war file
         - In backend it is doing the same thing which we have done with CLI

***
## Deploy War to Tomcat Automation
- First install the 3 plugins which we will use 1. build pipeline, 2. Maven Integration, and 3. deploy to container
- Create 4 project named: 
      - 1. HelloWorld-Test (maven project), 2. HelloWorld-Build (maven project), 3. HelloWorld-Deploy-Test, and 4. HelloWorld-Deploy-Prod
- Set the pipeline accordingly
- Now we need to configure the maven tools from manage jenkins > tools > select the maven option
- Once it done in 1st project clone the git url which we have used and also configure the maven command test
- In 2nd project do the same configuration but replace test command with install 
- Now in vM configure 2 servers one for test and other is prod and in both the server install tomcat9 and do the configuration as we have done while UI 
  in previous task (install tomcat9-admin, update username and password).
- verify the same by login into the ui from browser with username and password
- Now run the project pipeline and check the output
- In second project we will get the war file so now we will archieve this war file with artifact archive option
- Go to the second project build > configure and select the option archive artifacts and in that mention the path as **/*.war
- Now run the project again and now in build project console output you can see that our war file is archived
- Now we need to copy that war file to our test and prod environment so to do that we need to install one plugin name 'Copy archiract'
- Once it's installed go again to build job (2nd) > configure > general > select the option copy archive artifact
- In that mention which project can copy the archive, in our case we will mention "HelloWorkd-*" as our all the project starts with HelloWorld
- now in project 3 do the same configuration copy archive from and mentione the project name
- Now to copy the war files to container need to install one more plugin to copy file to container
- Once plugin install go to the project 3 and in post build action > the copy container with war file path **/*.war, in container path mention the path 
  which is /app, select tomcat9 from add server, provide credentials and URL of our test server which we installed on VM and 
- Same do the configuration for prod server in project 4
- Now we can also configure the poll SCM in project one so it will get trigger if any new commits comes to git code


***
## Jenkins Master-Slave
- We have seen one scenario that we can run the multiple jobs parallel.
- Now in industry there are around 40-50 project are on jenkins and might be possible there are multiple build are running at a time.
- so if the CPU has not capacity to run this much of load then your machine may get chock
- So to resolve this issue /jenkins master and slave comes into the picture.

### Jenkins Master 
- The work of jenkins Master is to assign the task to Jenkins Worker, Master will decides which job will runs on which master.
- It continuously checks the status of the Jenkins-Worker if it is stable or not, it is able to take my task or not.
- It is not like that if there is Jenkins slaves are there Master will not run any build, we also can run the build on the Master.
- Once build are run on slave it will take output from the Jenkis slave and will display it on Jenkins Master it self.

### Jenkins Slave
- The work of Jenkins slave is to take the tasks from the Jenkis Master and will execute the job accordingly.
- It will installed on different Os.

### Configure the Jenkis Slave
- Goto Manage Jenkins > Node & Clouds > Add Node > Give name of node > click on add for permanent
- Now need to configure the node
  - Number of Executor
  - Remote Root Directory -- Note that this directory should be created on the server 
  - Give Label Name
  - Select the option USe this node as much as possible
  - In launch method select option Lauch via ssh
  - Configure the credentials
  - Select the option Keep the node as much as online in availability option
  - Click on the save
- Once configuration saved, Install the java on that server and create directory /var/jenkins
- Then click on the Launch Agent 

### Assign Job to Jenkins Slave
- As now we have configured the linux slave machine.
- So what happening is whenever we run the multiple jobs at a time then it will randomly runs on the slave and master machine.
- Now what we want to achive is that we have one perticular job that should only run on the slave machine.
- This thing we can achieve with the label which we have set while configuring the linux slave, which is 'linux' in our case.
- So go to that job which we want to run on the linux slave  > configuration > general > select option restrict job to run perticular machine
- Then give the label name of slave machine > apply and Save
- Now if we run the other jobs and if it is running on slave and then we run the job which we want run on the slave machine then it will go in 
  pending even though master is free because of the configuration.

***
# Jenkins Security
## Enable/disable Login in Jenkins
![without_secur](https://github.com/007chiragshah/Jenkins/assets/131476637/5bf232c5-6f83-43e1-826c-553df2de9d37)

- Go to the manage jenkins > configure Global security.
- HEre if you remove the check mark from enable security and click on the save then when anyone want to login it will not ask for the password 
  and it will open with insecure mode.
- Same way you can update the access control part as you required.

***
# Jenkins Tips and Tricks

## Modify the Jenkins URL
![revers_proxy](https://github.com/007chiragshah/Jenkins/assets/131476637/3c051500-25b3-4557-9cb4-69b17764af2e)

- AS we are using the local DNS which is hitting IP of our machine, we can see this error when we goto the manage jenkins.
- So to remove this error goto the manage Jenkins > system > Jenkins location
- Here as you can see in URL ip is mentioned so update the URL and replace the IP with local dns which is jenkins.local and save.
- Now see in Manage Jenkins the error is gone.

***
## How to trigger jobs from external sources
- For this we will create one user say name jenkins_jobs
- Then create one role with read rights in overall and read and build rights from the job.
- Now assign that rights to new created user so now this will have rights to trigger or run all the jobs.

***
## Troubleshooting: Githooks throwing 403 forbidden errors?
- Hey, there!
- There's a chance your githooks won't trigger correctly with 403 erros. This is due to a jenkins major upgrade, which modified something called CSRF in 
  Jenkins, that protects you against DOS attacks.
- Info: https://jenkins.io/doc/upgrade-guide/2.176/#SECURITY-626

Resolution:
- Install a plugin named Strict Crumb Issue
- Go to Manage Jenkins -> Configure Global Security -> CSRF Protection > Select Strict Crumb Issuer > Click on Advanced > Uncheck the Check the session 
  ID box > Save it.
- It should look like this:

![csrf](https://github.com/007chiragshah/Jenkins/assets/131476637/27d193fa-d021-4b87-94e7-ebccc50a33b0)

***
# Jenkins and Email
## Integrate jenkins with AWS simple email service
- First ensure that mailer plugin is installed in jenkins.
- Now goto the amazon console and in amazon simple mail service register and verify your email
- Now in AMzone goto the SMTP setting > create SMTP creadentials > give the IAM user name > create
- Now download that credentials and again goto the Amazone email service for smtp details
- Now in jenkins goto the manage jenkins > configure system > Jenkins Location and there configure the email if not done
- Then on same page goto the Email notification do the configuration as below:
   - SMTP server - provide smtp endpoint from AWS email service > smtp setting
   - Click on advance
   - Provide SMTP username and password  which we have created on AWS and downloaded
   - Select the option use TLS
   - Provide the port for TLS support from AWS
   - Then provide email for reply to address
- Test the configuration, if it is successful you will get the test email from jenkins

***
## Integrate Jenkins with gmail
- There is only change in the SMTP details which are as below
  SMTP server: smtp.gmail.com
  SMTP USer: your email of gmail
  SMTP Pass: you gmail password
  SMTP Port: for TLS 587 and for SSL 465

***
## Add notification to jobs
- To do so goto the job > configure > post build steps > select email notification
- So here we have 2 options to select in which situation mail notification will come
   1. When any build has the issue 
   2. When build come back to normal
- Configure this and click on the save.
- Now goto the build environment and in shell pass the incorrect command lets say 'echo1'
- Then save the configuration and click on the build
- So now job will fail and if you check the output of console at below it is mentioned that email sent to chirags603@gmail.com as we have mentioned this 
  mail for reception.

- Jenkins Failed build 
![jenkins_console](https://github.com/007chiragshah/Jenkins/assets/131476637/a75c03b8-a999-46c6-adc0-38ecd12a218c)

- Faild build email
![gmail_notification](https://github.com/007chiragshah/Jenkins/assets/131476637/e8268cea-0918-46b0-9840-b0b478e04687)

- First success build after issue
![first_success_After_issue](https://github.com/007chiragshah/Jenkins/assets/131476637/881bbbb0-cd7b-4ad7-8569-4d78608a56de)

- First success notification that build come back to normal
![gmail_success](https://github.com/007chiragshah/Jenkins/assets/131476637/28ee67f3-adea-4324-bac7-01db0596618f)

- Another success build after build comeback to normal but this time no mail notification sent
![another_success build](https://github.com/007chiragshah/Jenkins/assets/131476637/ea1066c7-a83a-4f28-a7c5-3e93d34664bc)

- Now check the gmail and you will get the email from the jenkins with the whole console output.
- And once build comes to normal first time after some issue it will again sent one email say build comes to normal.
- And then after if build is giving successful outputs it will not sent an email

***
# Jenkins and Maven
## Install maven and git plugin
- Go to the manage jenkins > plugins and install maven integration and git plugins
- Keep note that git plugins might be installed at the time of jenkis installation so if you not found git plugins in available plugins check into 
  installed plugin.

***


***
## How to build JAR using maven
- First in jenkins goto the manage jenkins > tools > maven job > give the name of maven tool > slect the version
- Now goto the job > configure > build step > select invoke top-lvel maven targets > select maven version
- Now for our case we will create the jar so copy the build command '-B -DskipTests clean package' from github > jenkin > jenkins files and paste it in goals and save it.
- Now click on the build and it will first fetch the data from that space and store the output on that same space.

***
## Test the Code
- Once above installation done then need to test the code
- So for in build step add the same 'invoke top-lvel maven target and then select the maven version and in goals provide test.
- So it will fetch the test code from work space and run the test on that

***
## How to deploy JAR
- Take note that once all the test are success then deploy the jar because if any test is fail and if you deploy the jar then job will fail.
- So to deploy the jar go to job > configure > build steps > select option shell commands > give command java -jar /var/jenkins_home/workspace/Maven-Job/target/jar_file
- Remember that jenkins are storing data of every job in that work space.
- once done click on the build and check the console output.

***
## Display the test result with graph
![raph_test](https://github.com/007chiragshah/Jenkins/assets/131476637/93a151e9-7b9f-43b0-bea7-87928c858488)

- Behind the scene in maven as test is going it is creating one test report in the workpace/maven-job/target/surefirereports/*.xml
- so we need to copy this path because our root directory is workpace/maven
- go to the job > configuration > post build step > select option display JUnit test result report > provide the report path > save
- click on build for 2 3 times and it will display the result in graph

***
## Archive the archifect
- Jenkins gives facility to archive the result or jar in java
- So to do this go to the jon > configure > post build step > select the option archive the archifect
- HEre provide the path with respect to root directory which is target/*.jar in our case
- Then click on advance and selcet the option that archive artifacts only if build is successful as we do not want to archive failed build.

***
## Sent Email Notification of maven job
- Configure the email notification as we did earlier in previous task

***
# Jenkins and Github
## Crate the Git Server using Docker
- Before coming to this first check the requirements on - https://docs.gitlab.com/ee/install/requirements.html
- If your system is matching with the requirements then proceed further
- take the sample docker-compose image from https://docs.gitlab.com/ee/install/docker.html#install-gitlab-using-docker-compose


- And modify image little bit as below and update the docker-compose.yaml file
- Then run the command docker-compose up -d command to create the container.
- It will take time to install image and once image is installed check the logs of it 'docker logs -f git-server' so you can see it is getting installed and will take few minutes more to complete.
- Once it done then register its host which we have mentioned in docker-compose file to local dns.
- Then open the url in the browser. the username is root and change the password and then login.
- So this is it we have now our own git on the docker

***
## Create one repository
- Login into the git and create repo
- Then create one project under that repo.

***
## Create one user and assign that user to that project
- go to setting > user > create one user
- Then go the project > Manage access
- And assign the user and also assign the manage role to that user.

***
## Jenkins + Ansible + PHP + HTML CSS + MySQL + Shell script
- create one database in database container and table.

![db](https://github.com/007chiragshah/Jenkins/assets/131476637/6d6bd93a-12c2-4984-8105-85623a68f264)

- Then create one shell script as shown in the image for inserting the records into database.
- Also get one people.txt files with 50 names with age and then move both txt file and script to the db container
- Then run the script and then check into the database that records are inserted correctly.
- Login into mysql and check the table data, all the names where updated in the db

***
## Docker Nginx Web Server + PHP
- Create one image file which installed nginx over phpfpm.
- Once it installed then update the docker-compose file to add the web application from this new created image.

![php_nginx](https://github.com/007chiragshah/Jenkins/assets/131476637/bc0ac04c-89c9-4045-920e-059fb75b39d8)

- Once it done then run the 'docker-compose up -d' command to bring container up.

![index_php](https://github.com/007chiragshah/Jenkins/assets/131476637/ad018ff9-30a0-4dae-a8e2-2b7283399a79)

- Once it up then login into this container and prepare one index.php file at /var/www/html/

![jenkins_php](https://github.com/007chiragshah/Jenkins/assets/131476637/04f38bd4-8e1e-45eb-9f9a-71e0ae7dda88)

- Then on browser run 'jenkins.local:80' it will load the php page.

**Leaving this topic is highly based on the PHP**

***
***
## Create first jenkins file - pipeline as a code
###  Why we need pipeline as a code ?
- So there are few reasons we need pipeline as a code which are as :
  1. To create one pipeline in jenkins we need to create many jobs and also need o manage it.
  2. Once pipeline created and if after sometime if jenkins get crashed we need to build whole pipeline again.
  3. Continuously monitor the jobs and if any misconfig happens job may get failed.
- So because of these main reason we prefer the pipeline as a code.

### How to create pipeline code?
- Create one job and this time while creating the job choose the pipeline method.
- Then go into the job > configure > pipeline
- Select the Definition as pipeline script > select Hello World

![pipeline_code](https://github.com/007chiragshah/Jenkins/assets/131476637/a5c1ede5-ef32-4be1-8b55-9b35480074fa)

- So you can see it is simple script starts with pipeline and select agent any
- Here the stages are same as we creating the jobs and inside it we are mentioning the steps.
- Now click on the apply and save.
- Now when you click on the build now.

![stage_view](https://github.com/007chiragshah/Jenkins/assets/131476637/d6b8fd8d-deab-4440-b063-c11208f861fe)

- when build is done you can see we can see the stage view like this.

![multi_stage](https://github.com/007chiragshah/Jenkins/assets/131476637/734f1806-a8e2-4071-aef4-2779d62e1644)

- We can simply define the multiple stages for Testing, Deploy-test and deplot-prod and then build the job.

![multi_stage_view](https://github.com/007chiragshah/Jenkins/assets/131476637/00c13702-6831-4707-9090-0e643bb552c4)

- And the result of this multi-stage pipeline will be view like this.

### How to run command?
- So in this when we want to run the command we can pass it as 'sh command' in the steps section.
- We can pass the multiple commands as by mentioning sh every time before each commands or else we can do as sh ''' commands.. '''
- click on apply and saave
- build the job

### Environment Variable
- We can use the default global environment variable by defining in the command as below
-    sh 'echo build number is "${BUILD_ID}"'
- we can define mutiple valriables too in same command.
- Now how to define user define global variable ?
![user_def_glob_var](https://github.com/007chiragshah/Jenkins/assets/131476637/02ca92a1-c140-4b67-8193-d6fa2fb9f83f)

- So as you can see in the snap  we can declare the user define global environment variable at pipeline level as showing in the image.
- Now what if we want to declare the variable which can be use at stage level only means no other stage can use that variable say like local variable
![user_def_stage_levl_var](https://github.com/007chiragshah/Jenkins/assets/131476637/21aac33e-3122-4e4b-9a56-fcab5075a2dc)

- So to do this we need to declare the environment variable at stage level as shown in the image, this will only be used within the stage it declared.

### Parameters
- Now how we can use the parameters with pipeline as code.

![parameter](https://github.com/007chiragshah/Jenkins/assets/131476637/33897c8a-bb97-421d-b2b6-c929617e9039)

- So we can define the parameterised variable in pipeline as we have defined the environmental variables.
- We can define as many as we want as shown in the image.

### Input from the user
- As for Continuous delivery we need user input to run build on the deployment job
- So That also we can achieve with this but remember this only can define at the stage level.

![input](https://github.com/007chiragshah/Jenkins/assets/131476637/0b0c5f89-01f2-4f21-8667-edc9d46e4444)

- So if we need to user input for prod then we need to define that input before that deployment stage.
- So as you can see in the image we have define one stage to take confirmation from the user and if user click on yes, we should then only prod build get 
  deploy.

### Post action
- This will use when we want to perform any action after all build done.
- Lets say we want print mesaage if any build fail, success or if build failed or success we want to pront message so in such cases we can use 
  the post action. We can use the post syntax at stage level or pipeline level.
- Here we can use the functions such as always, unstable, success, failure, and changed. 
- So the syntax to use that is as: 
![post](https://github.com/007chiragshah/Jenkins/assets/131476637/adc67fd6-2bbd-4df3-882d-e7605cfb27aa)

***
## Pipeline as code - Short Trick
### Store Jenkins code on github and integrate
- So as we have discussed that we can store the code on git and from that we can fetch the code run the pipeline.
- So to do this create one new job 
- Go into job > configuration > pipeline > in definition select "Pipline script from SCM"
- Now in SCM select the Git > provide the repo URL > name the branch according to git repo main or master > provide the script path
- Then click on apply and save
- As you know we have mentioned the parameters and variables in our code but first when we build it shows only build option instead of build 
  with parameter as it does not know about the code.
- So first time when we build it will run the build with the default values which we have set 
- And now when you refresh the page and we can see now we have option build with parameter and now we can change the values.

### Wrire code in VS code -- Easy Way
- Now if we donot know how to build pipeline code structure do not worry
- Install Visual Studio code > in extension install Jenkinsfile extensiton > create new file as 'Jenkinsfile' > save file with no extesion
- So you can see as file save we have jenkins logo with our file name in VS code
- Now in that file just write the pipe and click enter you will have basic body structure of the code.

### User pipeline syntax from jenkins
- As we have body structure but we don't know the syntax then do not worry
- Create one job with pipeline > configure > at last you will see one link 'Pipeline Syntax' > click on that
- You will have another window open > go into that window > snippet generator
- In Steps select the option for which you want the script syntax for example i need syntax for write a command 
- So select option 'sh: shell script' > you will have one text box provide commands you want to execute > click on generate pipeline script
- Copy the output and past it in the steps of the code.
- No in this we can not see the options for the variable, parameters, global variables
- So for this we need to select options 'Declarative Derective Generator' which below the snippet generator
- Here you will find all that options.

***
## Easiest Way to write Jenkinsfile
- Install the plugin blue ocean.
- As we have discussed earlier we have 2 ways to create pipeline: 1. Script, and 2. Declarative.
- Till now we are using the script way but there is some issue.
- Suppose we are running one pipeline with 8 stages and it tool 3-4 hours to complete the 6 stages and at 7th stage it broke so now we have corrected the 
  issue which we got on 7th stage but now main problem is that we have to run it from 1st stage again and again it will take this much of time.
- So possible if we face this 2-3 times then our most of time get wasted so in such situation declarative pipeline will comes into the picture
- Once the plugin got installed we will get the new tabe named 'Open blue Ocean' on the left hand side.
- So click on that and you will have new window where you can see the created pipelines

![blue ocean view](https://github.com/007chiragshah/Jenkins/assets/131476637/530f696a-2aaa-4c55-ad16-2cedc9964759)

- Now click on the pipeline you want to run
- Then click on the run and click on the new generated build id then you have the view of pipeline as below

![pipeline_view_blue_ocean](https://github.com/007chiragshah/Jenkins/assets/131476637/76b93e7e-7489-4f82-b5c9-58fe514fa2bb)

