# The Era of Containers

## Traditional application Hosts 

In traditional application hosts, with many services (databases, proxy, web services, etc.) and applications, we usually have many physicals servers/machines. These machines communicate with each other through a network, which needs to be configured. Each of one has your own operational system. In addition to the financial costs (buying machines, for example), construction and maintenance costs are also very high: in each new application we have to buy machines (sometimes), install and / or configure operational system, install and/or configure the network, build and deploy the applications in several machines, etc.

In addition, it´s quite common to have servers with high processing power (and expensives...) and underutilized, with one or a few applications installed, where the whole environment is prepared for peaks of use, but most of the time we have a use well below of the maximum capacity... Waste of resources (http://leanmanufacturingtools.org/77/the-seven-wastes-7-mudas/)!

## Virtualization / Virtual Machines

Using a technology called Hypervisor (https://en.wikipedia.org/wiki/Hypervisor), that basically permits to virtualizate system physical resources, we can have virtualization, that basically mean to create computers inside computers, where each part uses part of HD, RAM and CPU. Thus, we can place our applications in our virtual machines, allowing a better use of the physical resources of the system and reducing an idleness.

It´s a good idea! So, what´s the problem? Well, to first, each virtual machine needs your own operational system. And we know that OS has a considerable cost (RAM, disk, processing). In addition also, we have a considerable configuration costs (ports, libraries, security, etc.).

## Containers

Containers also run on OSs too, but they don't need their own OSs, they share the OS of the machine where the containers are installed. Obviously, only with this, we already have a significant and reductive use of the resources of our machine. Also, due to the fact that there is no OS in the containers, they are much lighter and faster to load.
But, we need containers for what? If we need to reduce costs, it would be enough to install our applications directly on the server operating system, would not it?! Well, we have many other advantages using containers than install our applications directly on OS:

- What happens if two applications installed in the same OS needs the same network port? 
- What if an application consumes too many resources (memory, CPU), harming other applications? 
- And if one application need a distinct configuration (language, database, etc.)? 

All these questions have their solutions and answers without the use of containers. Basically, we have to separate and configure each of the applications. But, for this, the containers make all the work much easier!

# Docker

## Introduction

Docker is a software container plataform that uses a set of technologies (Docker Engine, Docker Compose, Docker Swarm, Docker Hub, Docker Machine, for example) that makes easier deploy and execute our applications. With Docker we can build agile software delivery pipelines to ship new features faster, more securely and with confidence for both Linux, Windows Server, and Linux-on-mainframe apps.
Docker automates the repetitive tasks of setting up and configuring development environments so that developers can focus os what matters: building software.

Some services are paid, but most of them are free. Even the Docker project is available on Github: https://github.com/docker. 
I installed Docker Community Edition for Windows (https://www.docker.com/community-edition) that is free.

## Installation

You can download and install from here: https://www.docker.com/community-edition. Docker is a service that runs in background. If you have success in your installation, the service will be running in background. Test the installation with the command ```docker version``` in a windows terminal. 

We have many prerequisites for *Docker for Windows* related to the Windows versions. There is a reason: Docker runs over a micro virtual machine: Alpine Linux, where Docker Engine runs. But, the technology that make this possible, Hyper-V (Hypervisor), isn't presents in all Windows versions, just in some of them.  If your environment don't attends the prerequisites, you can install *Docker toolbox* (https://www.docker.com/products/docker-toolbox). *Docker Toolbox* will install all that is need, including Oracle VirtualBox. One difference is that with Docker for Windows we can use native termine to run the commands, and with *Docker Toolbox* we use *Docker Machine* to run the comands.

I had some problems with *Docker Toolbox*. I use *Docker for Windows*. If *Docker for Windows* and *Docker ToolBox* don't work, try Play Docker: http://host2.labs.play-with-docker.com/.

# Docker in practice

## Important Concepts 

- Images: images are instructions that Docker follows to create a container. There many images available on [Docker Hub](https://hub.docker.com/)
- Layers: a Docker image is built up from a series of layers. Each layer represents an instruction in the image's Dockerfile. The layers are stacked on top of each other.

![teste](https://github.com/gustavogois/study-notes/wiki/docker/images/container-layers.jpg)

## Examples

### Hello World

```docker run hello-world```

# Docker commands

<table>
    <tr>
        <td>docker version</td>
        <td>Print docker version</td>
    </tr>
    <tr>
        <td>docker run [image_name]</td>
        <td>Create a container from image_name</td>
    </tr>
</table>

# References

- www.docker.com
- www.alura.com.br