# V Server setup

This document explains how to configure your V-server to use SSH key authentication

## Table of Contents

- [V Server setup](#v-server-setup)
  - [Table of Contents](#table-of-contents)
  - [Quickstart](#quickstart)
    - [Prerequisites](#prerequisites)  
  - [Setup Steps](#setup-steps)
    - [Create SSH-Key](#create-SSH-Key)
    - [Add ssh Public Key to authorized_keys](#add-ssh-Public-Key-to-authorized_keys)
    - [Deactivate password login](#deactivate-password-login)
    - [Install NGINX](#install-NGINX)
    - [Add configuration of NGINX](#add-configuration-of-NGINX)
    - [Git config in server](#git-config-in-server)


## Quickstart
### Prerequisites

- [Node.js](https://nodejs.org/) (v24 or later recommended)
- Acces data for a Virtual machine (Username, IP Adress, Password)


## Setup Steps

### Create SSH-Key

1. Generate a SSH key

Use the command: 

```
ssh-keygen -t ed25519
``` 
you can use default file or set the file where you want to save the key.


2. Check if the Key was correctly create

Use this command to check.

```
ls ~/.ssh/... (your file phath)
```

3. Connect to the server with your Password

```
ssh yourUsername@yourIPAdress
```

### Add ssh Public Key to authorized_keys

1. Add ssh Public key with ssh_copy-id

``` 
ssh-copy-id -i ~/.ssh/da/demo_ed25519.pub username@IPAdress
```

2. Test connection without password 

```
ssh -i ~/.ssh/da/demo_ed25519(the location of your SSH Key) YourUserName@IPAdress
```
  

### Deactivate password login 

1. adjust the configuration under '/etc/ssh/ssh_config'

```
sudo nano /etc/ssh/ssh_config
```

2. Find and edit the line 'Passwordauthatication no' to yes
save and exit

3. Restart the sshd service to reload the config changes

Test connection without password
```
ssh -i ~/.ssh/da/demo_ed25519(the location of your SSH Key) YourUserName@IPAdress
```

or in Window

```
ssh -i "$env:USERPROFILE\.ssh\key-ordner-vm\demo_ed25519" clemence-wandji@5.75.188.1
```

### Install NGINX

1. Packages update in Terminal 

``` 
sudo apt update
```

2. Install nginx 

```
sudo apt install nginx -y
```

3. status verification

```
systemctl status nginx.service
```

### Add configuration of NGINX

1. create new fiile `alternate-index.html´ in the lcation \var\www\alternatives

```
 sudo mkdir /var/www/alternatives
```

2. Create file `alternate-index.html´

```
sudo touch /var/www/alternatives/alternate-index-html
```

3. Check the File if this was created

Check folder `alternatives´

```
ls /var/www
```
Check file `alternate-index.html´

```
ls /var/www/alternatives
```

4. Add Configuration 

Open the alternatives Folder in nano
 
```
sudo nano /etc/nginx/sites-enabled/alternatives
```

Add and save this configuration

```
server{
listen 8081;
listen[::]:8081;

root /var/www/alternatives;
index alternate-index.html;

location /{try_files $uri $uri/ =404;}
}
```


Edit `alternatives-index.html´ File

```
<!doctype html>
<html>
<head>
        <meta charset="utf-8">
        <title> Hello, Nginx!</title>
</head>
<body>
        <h1>Hello, Nginx!</h1>
        <p>I have just configured our Nginx web server on Ubunt>
</body>
</html>
```

restart Nginx service

```
sudo service nginx restart
```

Check status

```
sudo systemctl status nginx.service
```
Check the changes in Webbrowser.


### Git config in server

1. update all packages

```
sudo apt update
```

2. Install git

```
sudo apt install git -y
```
2. Config userdata

Set Username:

```
git config --global user.name "Github username"
```
Set Email:

```
git config --global user.email "your email"
```

3. Generate ssh key in server

``` 
ssh-keygen -t ed25519 -C "YOURUSERNAME@IPAdress"
```
Read and copy the Key

```
 cat ~/.ssh/id_ed25519.pub
```

4. Github settings

add new ssh key in Github

8. Test Connection with github

```
ssh -T git@github.com
```


