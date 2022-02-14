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

_**If you have an older version installed on your machine, then follow the below steps otherwise ignore it.**_

Check if there is a Docker engine installed on your machine by using the below command in the terminal:

 $`docker`

If no Docker engine is installed, then it will show the below message:

If there is anything installed, it will show something below:
![image](https://user-images.githubusercontent.com/99684438/153947991-5fd337fa-5416-495b-a2e4-45ce8707a60b.png)

Older versions of Docker were called docker, docker.io, or docker-engine. If installed, uninstall using the following command:

$` sudo apt-get remove docker docker-engine docker.io containerd runc` 

It’s OK if `apt-get` reports that none of these packages are installed.

The contents of `/var/lib/docker/`, including images, containers, volumes, and networks, are preserved. If you do not need to save your existing data and want to start with a clean installation, refer to the **Uninstall Docker Engine Section** at the bottom of this page.

