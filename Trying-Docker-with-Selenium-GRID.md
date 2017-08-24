Trying GRID with Docker browser hub

First things to do - Install

Install Docker on your machine. https://docs.docker.com/engine/installation/#supported-platforms
Start docker.
To check containers in docker run

> docker ps -a

To setup selenium + Docker:

1. download container image
> docker pull selenium/hub
> docker pull selenium/standalone-chrome
and check selenium standalone there and start container
> docker images 
> docker run -p 4444:4444 --name selenium-chrome selenium/standalone-chrome

2. Run tests setting up to Docker container
> browser=dockerGC (via defaultProperties.properties)

## References
1. [Wiki Selenium Docker](https://github.com/SeleniumHQ/docker-selenium/wiki/Getting-Started-with-Hub-and-Nodes)
2. [Selenium Docker Images Repository](https://hub.docker.com/u/selenium/)