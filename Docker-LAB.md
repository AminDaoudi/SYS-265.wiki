For this lab, I configured and set up Docker so it is running successfully.

First, on VCENTER, I changed the network adapter from SYS-265 WAN to SYS-265 LAN

Next, I powered on my DOCKER01-AMIN VM and logged in using default username and password (champuser passwd: Ch@mpl@1n!22) 

First Thing I did when I logged in was adding a sudo user amin-adm to ubuntu:

I typed in sudo nano /etc/hosts and typed this in: 
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/43a5cd0c-e548-4c8f-931f-65ddf9c95cbd)
Then I saved it by hitting CTRL O then CTRL X to exit.

After that, I needed to add a user amin-adm:
I did this by typing "sudo adduser amin-adm"
then give it a passwd and full name. Then hit enter untill it says "is this information correct?"
type in "y" to confirm.
After this, I added "amin-adm" to be a sudo user using:
sudo usermod -aG sudo amin-adm
After this is completed, hit exit and relog in. (You could also power off and power on VM on VCENTER)
Once logged in, go to sudo nano /vi/etc/ssh/sshd_config to disable permitrootlogin. 
Type in "no" in front of PermitRootLogin in the text editor.

Next, run the command: "sudo apt-get install krb5-user samba sssd sssd-tools libnss-sss libpam-sss ntp ntpdate realmd adcli" (no quotes)

Once finished with filling in the promts that showed up, go to /etc/ntp.conf add "server amin.local" at the very bottom of the file. 

systemctl stop ntp
ntpdate aaddscontoso.com
systemctl start ntp 
systemctl status ntp

(if not a sudo user, type sudo in front of those commands)

Then I went to server manager on MGMT01 VM and added a new A record and PTR record for DOCKER.

Then I rebooted everything just to make sure it was working properly

Now, I am able to ssh into docker01-amin from powershell on mgmt01-amin

Install Docker:

sudo apt install apt-transport-https ca-certificates curl software-properties-common

Added the GPG key for docker:

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Run this after to add docker repository:
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

Then run:
apt install docker-ce
systemctl status docker       (Should show Active if not, do systemctl restart docker then try again)


Run the command "docker version" to disclose info from Docker and show that an account has permissions to view.
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/3970be5b-69d1-4c37-9a9e-c0e5dc6398ef)

Then I ran:
Docker run hello-world
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/16e646d6-dd85-4cfe-9a37-89b0963d4f35)

Next install Docker compose:

sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose 

sudo chmod +x /usr/local/bin/docker-compose

Unforchunetly, the command docker-compose --version was not working for me on powershell, putty or the docker01-amin VM even though it showed in the /usr/local/bin directory. This issue did not affect the rest of the lab witch I have learned. 

Creating Docker Image:

Run this command
docker run --rm archlinux:latest /bin/echo "Hello SYS-265 SNOWY DAYS"
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/20c02579-a640-4e12-81a3-44a4e0a54fcd)

Then run:
docker images
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/8ee4b425-a6c6-4dc0-be98-acd6e4de4616)

Docker Arch Linux Container: 
Type these commands:
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/b4cba349-7fbf-403f-9f33-a6f796046e2b)

Docker Web Application:
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/d56d6e05-e832-43d7-a1db-39e94935edff)

docker ps will give u the correct port number for your web server.

-d flag is used to run the container in the background. When you run a container with -d it means the container will run in the background.

-P flag is used to publish all exposed ports within the container to random ports on the host machine. 

Next install firewall and add these commands:
sudo apt install firewalld (dont forget that d at the end)
sudo firewall-cmd --permanent --add-port=(your port from the command docker ps)/tcp
sudo ufw disable
sudo firewall-cmd --reload
sudo firewall-cmd --list-all (confirm that your port was added) 
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/f87fd843-8402-4a0d-b9ad-5cc6b048fcae)

Open a web browser on mgmt01 and type in:
docker01-amin:portnumber   And it should look simaler to this: 
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/9b7ae4a9-fabd-437d-a836-3c816781589c)

Dockerized Wordpress:

wget https://raw.githubusercontent.com/docker/awesome-compose/master/wordpress-mysql/compose.yaml  
To install default configurations for wordpress
sudo systemctl restart docker
docker compose up -d
![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/fac8df71-11bb-4046-bae1-51e36fb34cdc)

Open a web browser and type in http://docker-amin:80

![image](https://github.com/AminDaoudi/SYS-265/assets/89942514/75b3ccee-e35f-455e-aae3-1959c288b6f6)

Should look like this.

End of GitHub>