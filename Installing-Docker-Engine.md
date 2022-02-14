**On this page, I will tell you how to install Docker Engine on Ubuntu 18.04.** 

Please note that most of the information on this page is taken from the original Docker website: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/#installation-methods).

***

#  Prerequisites

## OS requirements
To install Docker Engine, you need the 64-bit version of one of these Ubuntu versions:
* Ubuntu Impish 21.10
* Ubuntu Hirsute 21.04
* Ubuntu Focal 20.04 (LTS)
* Ubuntu Bionic 18.04 (LTS)

**I am using Ubuntu Bionic 18.04 (LTS), but actually the latest update of Bionic 18.04 (LTS) (_that is, Ubuntu 18.04.6 LTS (Bionic Beaver)_).**

## Uninstall Old Versions

_**If you have an older version installed on your machine, then follow the below steps otherwise ignore them and go directly to the [Installation Methods](https://github.com/BiswajitKDash/5G-Project/wiki/Installing-Docker-Engine#installation-methods) section.**_

Check if there is a Docker engine installed on your machine by using the below command in the terminal (every time, copy the code excluding the "$" sign):

 $ `docker`

If no Docker engine is installed, then it will show the below message:

![image](https://user-images.githubusercontent.com/99684438/153957282-cf3b2677-3c72-4a24-993d-181b2cd378a1.png)


If there is anything installed, it will show something below:
![image](https://user-images.githubusercontent.com/99684438/153947991-5fd337fa-5416-495b-a2e4-45ce8707a60b.png)

Older versions of Docker were called docker, docker.io, or docker-engine. If installed, uninstall using the following command:

$ ` sudo apt-get remove docker docker-engine docker.io containerd runc` 

It’s OK if `apt-get` reports that none of these packages are installed.

The contents of `/var/lib/docker/`, including images, containers, volumes, and networks, are preserved. If you do not need to save your existing data and want to start with a clean installation, refer to the [Uninstall Docker Engine Section](https://github.com/BiswajitKDash/5G-Project/wiki/Installing-Docker-Engine#uninstall-docker-engine) at the bottom of this page.

***

# Installation Methods

There are different ways to install Docker: 
* Most users set up Docker’s repositories and install from them, for ease of installation and upgrade tasks. This is the recommended approach.
* Some users download the DEB package and install it manually and manage upgrades completely manually. This is useful in situations such as installing Docker on air-gapped systems with no access to the internet.

Here I am using the first approach, one can also try the second one. The details of the second approach can be found under **Install from a package** section here: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/#installation-methods)


## Install using the repository

Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.

### Set up the repository
Follow the below steps.
1. Update the `apt` package index and install packages to allow `apt`to use a repository over HTTPS:

$ `sudo apt-get update`

$ `apt-get install ca-certificates curl gnupg lsb-release`

2. Add Docker’s official GPG key:

$ `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

3. Use the following command to set up the **stable **repository. To add the **nightly **or **test **repository, add the word `nightly` or `test` (or both) after the word `stable` in the commands below. [Learn about nightly and test channels](https://docs.docker.com/engine/install/).

$ `echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

### Install Docker Engine
1. Update the `apt` package index, and install the latest version of Docker Engine and containerd, or go to the next step to install a specific version:

$ `sudo apt-get update`

$ `sudo apt-get install docker-ce docker-ce-cli containerd.io`

2. To install a specific version of Docker Engine, list the available versions in the repo, then select and install:
* a. List the versions available in your repo:

$ `apt-cache madison docker-ce`

![image](https://user-images.githubusercontent.com/99684438/153953488-ae1ae3e1-65d8-4c1d-8895-a7574fbf3c14.png)


* b. Install a specific version using the version string from the second column, for example, 5:18.09.1~3-0~ubuntu-xenial.

$ `sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io`

For example,

$ `sudo apt-get install docker-ce=5:18.09.1~3-0~ubuntu-xenial docker-ce-cli=5:18.09.1~3-0~ubuntu-xenial containerd.io`

3. Verify that Docker Engine is installed correctly by running the `hello-world` image.

$ `sudo docker run hello-world`

This command downloads a test image and runs it in a container. When the container runs, it prints a message and exits. The message can be like below.
![image](https://user-images.githubusercontent.com/99684438/153953854-42380147-4169-4589-938e-053d8743a0ee.png)

***
## Uninstall Docker Engine

1. Uninstall the Docker Engine, CLI, and Containerd packages:

$ `sudo apt-get purge docker-ce docker-ce-cli containerd.io`

2. Images, containers, volumes, or customized configuration files on your host are not automatically removed. To delete all images, containers, and volumes:

$ `sudo rm -rf /var/lib/docker`

$ `sudo rm -rf /var/lib/containerd`

You must delete any edited configuration files manually.

