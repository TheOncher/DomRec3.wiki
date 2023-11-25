# The DomRec3 Project

**This Project is made open source for your enjoyment, Feel free to download and setup the System for yourself in your on-prem environment.**

## --- Disclaimer! ---

**This Project is at its core a Network Mapping System with C2 Options baked in between.**
**This is NOT a Monitoring System, a SIEM, or any other type of infrastructure threat analysis system.**

## --- System Architecture ---

**The Project is built primarily with Docker Containers and its purpose is to be flexible, dynamic and provide an isolated environment for each type of Mapping/Reccounssience DomRec does individually, For example, if you take down the firewall container, it does not affect the Network Devices Container.**
**If you take down the DB Connector, all other connectors will keep the gathered data inside themselves until you start up the DB Connector again.**
**When you download the repository you can see a few folders named "BE/FE Service - <SERVICE_NAME>", each one of them is a docker container and a part of the DomRec System, When using the Linux/Windows Setup Scripts or via the Frontend setup, DomRec will build the final Containers from the images pulled from Docker Hub and the data from those folders and run them.**

## --- Containers Architecture ---

**Each Container has its own docker image to upload and use, All docker images have all dependencies inside and are ready to run with the provided "docker run" command to up the container. All containers are connectors of the System, Each individual connector talks to the database connector exclusively (Unless using a Master-Slave load balancing mode), and only the database connector talks to all other connectors and to the databases themselves.**
**[The Docker Hub Images Link](https://hub.docker.com/u/theoncher)**

### The Containers

**The Database Connector ---------> (BE Service - Database)**

**[Database Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-Database-Connector)**

**The Frontend Connector ---------> (FE Service - Frontend GUI)**

**[Frontend Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-Frontend-Connector)**

**The LdapDirectory Connector ---> (BE Service - LdapDirectory)**

**[LdapDirectory Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-LdapDirectory-Connector)**

**The NetworkDevices Connector -> (BE Service - NetworkDevices)**

**[NetworkDevices Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-NetworkDevices-Connector)**

**The Firewall Connector -----------> (BE Service - Firewall)**

**[Firewall Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-Firewall-Connector)**

**The Virtualization Connector ----> (BE Service - Virtualization)**

**[Virtualization Connector Documentation](https://github.com/TheOncher/DomRec3/wiki/DomRec3-%E2%80%90-Virtualization-Connector)**