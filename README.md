# docker-task-1
# Docker on AWS EC2 – My Learning Task

## Task Given:
Install Docker on EC2 and explore Docker Images, Containers, Volumes, and Networks.


## Step 1: Creating EC2 Instance

I created an AWS EC2 instance with Ubuntu OS and connected to it using SSH.


## Step 2: Installing Docker

I installed Docker using below commands:

sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
Then I checked Docker version:


docker --version
Docker is working successfully.

Step 3: Docker Images
I practiced Docker image commands:


docker images
docker pull nginx
From this, I learned how Docker images are downloaded and listed.

Step 4: Docker Containers
I created and managed containers using:


docker ps
docker ps -a

Step 5: Docker Volumes
I created a Docker volume and inspected it:


docker volume create myvolume
docker volume ls
docker volume inspect myvolume


Step 6: Docker Network
I created a custom Docker network:


docker network create mynetwork
docker network ls
docker network inspect mynetwork
Then I used that network when running a container:

bash

docker run -d --network mynetwork --name net_nginx nginx
