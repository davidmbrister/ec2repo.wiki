
# Docker and docker-compose Notes

**TODO:**

Basic info on rudimentarily getting my Laravel project in a container: https://github.com/aschmelyun/docker-compose-laravel

Useful tutorial, almost all is relevant when deploying on Amazon Linux: https://dev.to/aschmelyun/the-beauty-of-docker-for-local-laravel-development-13c0
> according to the readme in the above repo, you should run: `docker-compose up -d --build site`
> before moving the Laravel files into src. 
> If I'm starting a new project and not moving files into src, run: `docker-compose run --rm composer create-project laravel/laravel`

> Once the docker files are defined as I want, I run: `docker-compose up -d --build` 
> ... if not I can run `docker-compose down` and rebuild.
To run any of the services the utilize lots of command line tools (e.g. NPM, Composer), you issue commands to the container to process, rather than 'SSHing' into the containers, although SSH is apparently possible with a command like: `docker-compose exec {container_name} /bin/sh`

When issuing commands, say to install a bunch of node modules, the commands I'll typically use are:
> docker-composer run --rm composer require {vendor/package}
> docker-compose run --rm npm install (uses package.json)
> docker-compose run   --rm npm run dev (to bundle everything with Laravel's Mix webpack wrapper)
> docker-compose run --rm artisan migrate

## Database 
To manage the database, I tried using tableplus at some point, but had some trouble. I resorted to following method:
`docker-compose exec {container-name} bash` which opens a shell for the named service. From here I can create a new database user if I'm starting a shell to deal with the mysql container. First, log in as root:
 -  `mysql -u root -p`
 -  create the user: `GRANT ALL ON homestead.* TO 'LMSuser'@'%' IDENTIFIED BY 'secret';`
 -  Flush the privileges to notify the MySQL server of the changes: `FLUSH PRIVILEGES;`
 -  EXIT;
 -  exit the container `exit`
> CAVEAT: 
> if I'm not able to get the SQL container working, for example with commands like `artisan migrate`,
> I can check what the container has defined as it's environment variables by the following commands:
> `docker-compose exec {container-name} /bin/bash` && `echo ${environment-variable}(from docker-compose.yml`
> it's also possible to change the mysql password within mysql *as root* with `ALTER USER 'user'@'hostname' IDENTIFIED BY 'newPass';`
> To log into mysql service from my localhost, this seems to work: `mysql -h localhost -P 3306 --protocol=tcp -u root -p`

## Deploy
> - Set up Docker and Docker Compose on a remote Ubuntu server
> - Send files to a server using rsync
> - Use git and GitHub to commit, push, and pull files to a remote server
> - Run docker-compose on the remote server to deploy your app

- change port to 80 in a docker-compose.prod.yaml
- make sure you have a **non-root user** with sudo priveleges. These seems to be the case by default with ec2-user on an amazon-linux image
- create a folder for the project in home/ec2-user/(laravel-docker)
- use rsync. Syntax: rsync (options) (location) (destination)
- my rsync command `rsync -avzhe "ssh -i ~/.ssh/CkecPair.pem" . ec2-user@ec2-13-59-233-171.us-east-2.compute.amazonaws.com:/home/ec2-user/laravel-docker`
- after rsyncing from local project root, SSH back into server `ssh -i "~/.ssh/CkecPair.pem" ec2-user@ec2-13-59-233-171.us-east-2.compute.amazonaws.com`

### downloading docker and docker-compose
- great gist for Amazon Linux docker installation: 
  > https://gist.github.com/npearce/6f3c7826c7499587f00957fee62f8ee9
- verify that the service is running with `sudo systemctl status docker`
- **build the container network** from the prod.yml `docker-compose -f docker-compose.prod.yml up -d --build`
- once it's built, change the .env DB_PASSWORD to the password in your prod.yml MYSQL_PASSWORD field

### If you screw up and need to start over:
- docker-compose down
- sudo rm -r laravel-docker/*
- rsync the files back to the server
  - Download: `rsync -avzhe "ssh -i ~/.ssh/CkecPair.pem" ec2-user@ec2-13-59-233-171.us-east-2.compute.amazonaws.com:/home/ec2-user/laravel-docker/* .`
  - Upload: `rsync -avzhe "ssh -i ~/.ssh/CkecPair.pem" . ec2-user@ec2-13-59-233-171.us-east-2.compute.amazonaws.com:/home/ec2-user/laravel-docker`
  - (update: use `rsync -avzh . ec2:/home/ec2-user/laravel-docker`)
- Make sure nginx build file has EXPOSE 80 (it seemed not to work without this line)
- check passwords in docker-compose.prod.yml and in .env
- .env DB_HOST is mysql not localhost
- Run docker-compose run -f “docker-compose.prod.yml” -d —build”
- docker-compose ps
- Check that it’s accessible at domain 
- make sure you can migrate tables and if not refer to the caveat above.

### **Cred**: 
   #### Main EC2 Laravel App user creds:
    UN: davidmurdockbrister@gmail.com
    PW: tWQxVTscJd3fJ
   #### EC2 Laravel App mysql connection:
    UN: homestead
    PW: 88Gxfr!ExnyrD



### how to get a basic deployment flow
- clone the working setup on the server with rsync
- docker-compose down and rm -r laravel-docker/*
- create a git repo for it (locally) and make sure it successfully runs as a container, locally (?I hope it does?)
- set the upstream to match the repo created on the EC2 instance
- refer to this https://alphacoder.xyz/git-push-to-an-aws-ec2-remote-using-a-pem-file/
- do a test push and see if the project works (??scary, can't imagine this going off without a hitch?)
- **if this works**, take a break and build the application
- **later**, interpose gitlab CI/CD in this process, so that gitlab accepts pushes to master and staging and tests/sends them along to EC2. This is also where I could put commands to update any vendor packages (e.g. composer update)?? *Here, I will have to be careful because any updates on Staging must happen on Production, which means they have to update concurrently from the same repos*.

## Setting up and pushing to repo on EC2 (Amazon Linux 2)

`git remote add ec2remoterepo ssh://ec2-user@3.22.20.104/var/repo/website.git` 
`git push ec2remoterepo master`  <--- This doesn't work until I set up SSH for git (which is maybe not the AWS way to do this)

=================

*Youtube comment with fair considerations*
"This is a good guide, and I'm sure one many people will be interested in. A few things worth noting for anyone watching:
Please do not expose 3306 (MySQL) to the internet! Either change the docker-compose file to remove the port binding or setup a firewall on the host machine. On a Ubuntu machine, enabling the firewall is simple:
# Allow SSH access (you need this for remote access)
sudo ufw allow ssh
# Allow HTTP (port 80. You need this for web traffic)
sudo ufw allow http
# Enable the firewall
sudo ufw enable
**You can add more advanced rules if you want to secure access to SSH from your own IP address**. Using a search engine of your choice look for something like "ubuntu ufw rules".
If you're using SSL you also need to enable HTTPS access:
# Allow HTTPS (port 443)
sudo ufw allow https
You can still access MySQL even with it behind a firewall using a program like datagrip or mysqlworkbench. Both of these programs have options for managing remote MySQL instaces over ssh.

Additionally, it's worth noting that if you're using github/gitlab to deploy changes to your production system, you should also run commands to update your vendor dependencies such as composer update. These dependencies are not pulled automatically.
Remember, if you're uploading with rsync anything in your local directory will be sent to the server. Keep personal or sensitive information out of it! Rsync may also require the "-e" flag for encryption of data in transit: "rsync -avzhe ssh . user@host:path". I always use it, some versions of rsync may not require it but better safe than sorry!"


##NOTES
.gitignore MUST ignore node_modules, vendor, anything else?? (.env is ignored by default)
the docker-compose files should not have hardcoded environment variables; see: https://docs.docker.com/compose/environment-variables/#setting-environment-variables-in-containers
> I wanted to use CodeDeploy to host the application on github but that's not working, so..:
> 
> `ssh-keygen -t rsa -C "your-email@gmail.com"` 
> 
> `eval "$(ssh-agent -s)"` 
> 
> `ssh-add ~/.ssh/id_rsa` 
> 
> `cat ~/.ssh/id_rsa.pub` 


