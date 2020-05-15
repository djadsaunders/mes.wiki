# MES Quick Start

> These instructions assume you are running in Linux. The shell scripts, in particular, will not work on other operating systems but could be easily modified.

> You will need a local installation of Docker

### 1. Build the source (optional)

In a command shell, go to the MES directory and run `build-all.sh`

> You will need a local installation of Java 8 JDK for this step

### 2. Create the Docker images

In a command shell, go to the MES directory and run `docker-compose build`

Running `docker images` should the images created for the services.

### 3. Start Docker images

In a command shell, go to the MES directory and run `docker-compose up`

This will start all the required containers.

### 4. Start the test simulation

In a command shell, go to mes-test-data and enter `run-sim`

> You will need a local installation of Java 8 JDK for this step (TODO: package the test app in Docker to avoid the need for JDK)

### 5. Open the UI

In a command shell, go to the ui-angular directory and enter `ng serve'

Browse to localhost:4200 to view the UI

> You will need a local installation of Angular/NodeJS?? for this step (TODO: package the UI in Docker to avoid the need for this installation)
