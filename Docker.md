# The way to the Docker...

## Traditional application Hosts 

In traditional application hosts, with many services (databases, proxy, web services, etc.) and applications, we usually have many physicals servers/machines. These machines communicate with each other through a network, which needs to be configured. Each of one has your own operational system. In addition to the financial costs (buying machines, for example), construction and maintenance costs are also very high: in each new application we have to buy machines (sometimes), install and / or configure operational system, install and/or configure the network, build and deploy the applications in several machines, etc.

In addition, it´s quite common to have servers with high processing power (and expensives...) and underutilized, with one or a few applications installed, where the whole environment is prepared for peaks of use, but most of the time we have a use well below of the maximum capacity... Waste of resources (http://leanmanufacturingtools.org/77/the-seven-wastes-7-mudas/)!

## Virtualization / Virtual Machines

Using a technology called Hypervisor (https://en.wikipedia.org/wiki/Hypervisor), that basically permits to virtualizate system physical resources, we can have virtualization, that basically mean to create computers inside computers, where each part uses part of HD, RAM and CPU. Thus, we can place our applications in our virtual machines, allowing a better use of the physical resources of the system and reducing an idleness.

It´s a good idea! So, what´s the problem? Well, to first, each virtual machine needs your own operational system. And we know that OS has a considerable cost (RAM, disk, processing). In addition also, we have a considerable configuration costs (ports, libraries, security, etc.).

