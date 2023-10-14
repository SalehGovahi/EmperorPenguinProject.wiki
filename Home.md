## Project description :

Saber is a sys admin in part software group. He uses Open-source tools in self-hosted mode to meet the needs of company .He haS ruuned tools lika **grafana** and **prometheus** in self-hosted mode several times manually and by entering various commands until he was asked to use the imgproxy tool in company environment.This time he decided to create automatic process to use at first for imgproxy and use for other Open-source tools in company .I write my way in this project and descript commands that I use for this project here .

#

## First Phase (Preparation of test environment with virtual machine) :

At first I installed a **Debian version 11 netinstall** as virtual machine in vmware. I should add that I have a Debian 12 in my computer as a dual boot operating system .I write task and its related function below .

Tasks to be done in this phase :

1.  ### Set the address of the Debian packages repository as the place to receive Debian packages based on the value on project description file :
	Function name: *_setRepository*
	To do this task I wrote a configuration file based on value in project description file and to replace data in my system sources with my configuration file data uses command cat to open my file and command tee to replace data. After doing these commands updates packages source.

2. ### Configuring network (Set DNS and IP and Gateway) :
	Function name: *_configInterface*
	Like a task before I wrote a configuration file based on IP , Gateway and DNS in project description file and to replace data in my system network interface file with my configuration file data uses command cat to open my file and command tee to replace data. After doing these commands restarts networking and NetwrorkManager services.
3. ### Set NTP timeserver to ‫asia.pool.ntp.org‬ :
	Function name: *_setNTP*
	At first function checks that if ntp package is installed on your system or not and after that Like 2 tasks before it replaces data in my NTP configuration file in /etc/ntp.conf with my configuration file data uses command cat to open my file and command tee to replace data. After doing these commands restarts NTP service.
4. ### Create a user with mentioned name and password and set expiration date for user and its password :
	Function name: *_makeUser*
	This function creates a user with command useradd and flag -e to set its expiration date, set user's password with command chpasswd, set expiration date of password with command chage and after all give sudo grant to created user with command usermod.
5. ### Changing password of root user : 
	Function name: *__changeRootPassword*
	Function changes password of root user with replacing root info pattern in chpasswd.
6. ### Changing password of root user : 
	Function name: *__changeRootPassword*
	Function changes password of root user with replacing root info pattern in chpasswd.
7. **Writing a script to show wanted information in project definition file** : 
	Function name: *_writeProccessScript*
	Function writes command ps with flags -U and -o to list proccess and filter command output with command awk to show wanted proccesses.
8. ### Installing SSH : 
	Function name: *_configSSH*
	This function install ssh -server and ssh-client with command apt-get with flag -y to force install these packages.
9. ### Set nftable firewall so that makes only port number 22 accessible from outside of the device : 
	Function name: *_configNftable*
	This function at first adds making accessible rule to nftable ruleset and after that write and apply ruleset with command nft and flag -f to do wanted work. After all it restarts nftable service to run this server again with done works .

#

## Second Phase (Setting up imgproxy) :

In this phase I had to do tasks in below with connecting ssh to virtual machine that prepared in last phase .

Tasks to be done in this phase :
1. ### Cloning imgproxy code from its github repository :
	Function name: *_cloningImgProxy*
	This function clones imgproxy to directory /opt/project with command git clone.
2. ### Installing imgproxy dependency :
	Function name: *_installLibVips*
	Before running this function I appended two new repository sources to avoid conflict in installing dependency (libvips-dev) with help of function *_setLibvipsSources*. After that main function of the task installs libvips-dev package with command apt-get and flag -y to force to install it.
3. ### Installing latest version of Golang compiler :
	Function name: *_installGolangCompiler*
	At first function removes path folder of Golang if it exists and after that downloads and uncomperresed downloaded file and moves its folder to /usr/local with commands wget, tar and mv. After all sets Golang environment variables.
4. ### Compiling imgproxy :
	Function name: *_runningImgProxy*
	This function compiles imgproxy with given command in project description file.I added flag -buildvcs=false to compiling command to avoid error exit 128 while compiling imgproxy. I should add that before running this function another function will be run that set DNS to avoid connection problem caused by fitering or sanctions while compiling imgproxy .
5. ### Making a unit file in directory of systemd services to run or stop imgproxy :
	Function name: *_setImgProxyUnitFile*
	This function at first downloads created unit file from past that uploaded to github and after that moves downloaded file to the directory of systemd services with name imgproxy.service. Then it restarts daemon and enbles and starts imgproxy service to set imgproxy autostart. After all it checks that imgproxy is enabled and started .
6. ### Check imgproxy is running healthily :
	Function name: *_setImgProxyUnitFile*
	According to the document of imgproxy , function checks imgproxy that is running healthily with curl to localhost:8080/health and check http response. if http response is equal to 200 it shows that imgproxy is running healthily.
7. ### Set nft firewall in way that accessible port of imgproxy from outside of the device :
	Function name: *_accessiblePort8080*
	According to the document of imgproxy , function checks imgproxy that is running healthily with curl to localhost:8080/health and check http response. if http response is equal to 200 it shows that imgproxy is running healthily.

#

## Third Phase (Implementation of a web server) :

In this phase I had to do tasks in below with to run script of phase 2 with http request .I wrote a webserver with Flask.

Tasks to be done in this phase :

1. ### Define a path with name /run_script to start script after request to this address
2. ### Define a path with name /check_script to check running status of script
3. ### Define a path with name /roll-back to roll back configurations done in script

To do all task mentioned i define 2 functions with names run_script to run bash script with subproccess library and rollback to run rollback script also with subproccess library.
To check status of running script I defined a global variable and when webserver wants to check running script and resturn related http response checks this variable.
I should add that webserver runs at localhost:8000

#

## Fourth Phase (Dockerise the app) :

1. ### Use official image of imgproxy
2. ### Use latest version of docker-composer
3. ### Define all environment variables in .env file to use in docker-compose file
4. ### Use latest version of Prometheus
5. ### Configue Prometheus and imgproxy in a way that metrics of imgproxy be able to see in Prometheus
6. ### Using Grafana and make a dashboard with metrics of imgproxy
7. ### Configuring Nginx in way that user should use password to access the user interfaces.

To do all task mentioned I defined 2 port for imgproxy (8080 for normal running and 8081 for its metrics). After that I defiend prometheus job in prometheus.yml listens port 8081. Finally in grafana I set its datasource to listens port prometheus:9090 and after login to grafana panel import its related dashboard to see imgproxy metrics

Thanks for your reading a lot . Send your feedbacks and suggestions to improve the project via these mentioned ways. Thanks again

[Telegram](https://t.me/SalehGovahi) | [Github](https://github.com/SalehGovahi) | [Email](mailto:saleh.govahi@gmail.com)