# The Era of Containers

## Traditional application Hosts 

In traditional application hosts, with many services (databases, proxy, web services, etc.) and applications, we usually have many physicals servers/machines. These machines communicate with each other through a network, which needs to be configured. Each of one has your own operational system. In addition to the financial costs (buying machines, for example), construction and maintenance costs are also very high: in each new application we have to buy machines (sometimes), install and / or configure operational system, install and/or configure the network, build and deploy the applications in several machines, etc.

In addition, it´s quite common to have servers with high processing power (and expensives...) and underutilized, with one or a few applications installed, where the whole environment is prepared for peaks of use, but most of the time we have a use well below of the maximum capacity... Waste of resources (http://leanmanufacturingtools.org/77/the-seven-wastes-7-mudas/)!

## Virtualization / Virtual Machines

Using a technology called Hypervisor (https://en.wikipedia.org/wiki/Hypervisor), that basically permits to virtualizate system physical resources, we can have virtualization, that basically mean to create computers inside computers, where each part uses part of HD, RAM and CPU. Thus, we can place our applications in our virtual machines, allowing a better use of the physical resources of the system and reducing an idleness.

It´s a good idea! So, what´s the problem? Well, to first, each virtual machine needs your own operational system. And we know that OS has a considerable cost (RAM, disk, processing). In addition also, we have a considerable configuration costs (ports, libraries, security, etc.).

## Containers

Containers also run on OSs too, but they don't need their own OSs, they share the OS of the machine where the containers are installed. Obviously, only with this, we already have a significant and reductive use of the resources of our machine. Also, due to the fact that there is no OS in the containers, they are much lighter and faster to load.
But, we need containers for what? If we need to reduce costs, it would be enough to install our applications directly on the server operating system, would not it?! Well, we have many other advantages.

What happens if two applications installed in the same OS needs the same network port? What if an application consumes too many resources (memory, CPU), harming other applications? And if one application need a distinct configuration (language, database, etc.)? All these questions have their solutions and answers without the use of containers. Basically, we have to separate and configure each of the applications. And for this, the containers make all the work much easier!

# References

- www.alura.com.br