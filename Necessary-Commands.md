# Docker: Necessary Commands

**Run Docker without sudo**
-To create the docker group and add your user:

Create the docker group.

$ `sudo groupadd docker`

Add your user to the docker group.

$ `sudo usermod -aG docker $USER`

Here, in the place of user we need put our user name. Get user name by using $ `whoami` command. then put that user name as `${username}` in the place of $USER.

**IMPORTANT: Log out and log back in so that your group membership is re-evaluated.**
- Restart the docker daemon

$ `sudo service docker restart`

If you are on _**Ubuntu 14.04-15.10**_, use docker.io instead:

$ `sudo service docker.io restart`

***


$ `docker run `
- will run a container of an image

$ `docker ps`
- gives the list of running containers in the host

$ `docker ps -a`
- gives all the containers in the host, running + previously running

$ `docker stop <container name/id>`
- Stops a running container

$ `docker rm <container name>`
- to remove a container, note first stop a running container then remove it

$ `docker images`
- gives the list of images and their sizes

$ `docker rmi <image name>`
- removes an image, make sure to remove container before removing the image

$ `docker pull <image name>`
- only pulls the image and store it the host, but not runs in a container

$ `docker run hello-image` command existed instantly as it only runs the image and there is nothing to do. We can hold it like using
$ `docker run hello-image sleep 5`  it will sleep 5 sec and the exited.

$ `docker exec <container name>`
- executing a command on a running container to see what is inside the container

Run command with attach and detach mode

$ `docker run <container name>`
- will run the command in attach mode, which means it will show the work progress in CLI live

$ `docker run -d <container name>`
- will run the command in detach mode, which means it will work behind the scree and will promptly shows the CLI to execute another command