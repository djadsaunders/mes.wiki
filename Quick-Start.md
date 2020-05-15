# MES Quick Start

### Before you start

You will need the following environment

* Linux O/S. The shell scripts in particular are written for Linux. Other than that, the system should work on other operating systems but it hasn't been tested.
* A local installation of Docker
* Java JDK 8. This is required to build the source (if you choose to do so) and to run the simulation app.
* A local installation of Angular 2 (I am using v7.3.6)
* A local installation of NodeJS (I am using 11.15.0)

TODO: create Docker images for test and UI applications to remove the need for Java, Angular and NodeJS installations.

### 1. Build the Java source (optional)

The source already comes with pre-built JARs but if you want to rebuild, in a command shell, go to the MES directory and run `build-all.sh`

### 2. Create the Docker images

In a command shell, go to the MES directory and run `docker-compose build`

Running `docker images` will list the new images created.

### 3. Start Docker images

In a command shell, go to the MES directory and run `docker-compose up`

This will start all the required containers.

Running `docker ps` should show containers for `dc-service, rt-service, query-service, kafka, zookeeper, mariadb`

You can view the API documentation for some services as follows:

    Data Capture Service: http://localhost:8080/swagger-ui.html
    Real-Time Service: http://localhost:8082/swagger-ui.html
    Query Service: http://localhost:8081/swagger-ui.html

### 4. Start the test simulation

In a command shell, go to mes-test-data and enter `run-sim`

If the log level is set to DEBUG, you will see HTTP POST messages periodically with return codes of 200 (if things are working as they should)

### 5. Open the UI

As the source code does not contain any NodeJS modules, you will need to create them. In a command shell, go to the ui-angular directory and enter `npm install` (you may need to run this as root, e.g. `sudo npm install`)

When this is complete, run `ng serve` and then browse to localhost:4200 to view the UI
