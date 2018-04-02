# Welcome to the Wikinets Research wiki!

Hello! This is my contribution for the Linux final project.<br/>
Yasir found a great website with full documentation of LAMP as well as Mediawiki installation. 

Here are the Links  

[How to Install Mediawiki for Ubuntu](https://www.linuxbabe.com/ubuntu/how-to-install-mediawiki-ubuntu-16-04-apache-nginx)<br/>
and<br/>
[How to Install LAMP](https://www.linuxbabe.com/linux-server/install-apache-mariadb-and-php7-lamp-stack-on-ubuntu-16-04-lts)

*You have the option to install **LEMP** as well, I tried both, but found **LAMP** to be more user friendly for me anyways*

Of course not everything went smoothly when following the links above. They were very useful but I found the rest of the information through a youtube video below.

[Setup a Wiki - Youtube Tutorial](https://www.youtube.com/watch?v=GCeEPCDGMkA)


Here is what I gathered from both resources above to install mediawiki. 

# Installing LAMP 
## Step 1: Update Ubuntu 
> sudo apt-get update

>sudo apt-get upgrade

>sudo apt-get dist-upgrade

# Apache
## Step 2: Install Apache 

>sudo apt-get install apache2 apache2-utils 

now you will want to make sure apache2 is active and running 

>systemctl status apache2

if it is not running, enter this command 

>sudo systemctl start apache2

then run this command to make sure Apache2 runs automatically after reboot

>sudo systemctl enable apache2 

Let's test if its working. Enter _localhost_ into the web address bar. It should show as the image below.

![](https://patrikkopra.files.wordpress.com/2014/09/apache2-localhost.png)

now you can change owner of the web root directory. change `www-data` to user

>sudo chown www-data /var/www/html/ -R

# Mariadb 
## Step 3: Install Mariadb

Let's install Mariadb and then check to see if it is active 

>sudo apt-get install mariadb-server mariadb-client
>systemctl status mysql









