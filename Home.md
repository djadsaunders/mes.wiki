# MES Experimental Project

This project uses the MES domain to experiment with various technologies, including `Microservices, SpringBoot, Node.JS, Vue, Angular 2, Kafka, Docker`

MES (Manufacturing Execution Systems) sit just above the machines and low level systems in manufacturing environments. They collect data from machines and use it to improve performance, reduce waste etc. They may also control the machinery directly.

[Quick Start](/djadsaunders/mes/wiki/Quick-Start)

# Project Structure

    /dc-service                    // data capture service to process signals
    /rt-service                    // real-time service to push signals to a real-time datastore
    /query-service                 // query service encapsulating queries to run against the real-time datastore
    /query-service-nodejs          // version of the query service written in NodeJS (rather than Java)
    /mes-test-data                 // utility application to run test/demo data
    /ui-angular                    // sample UI written in Angular 2
    /ui-vue                        // sample UI written in vueJS
    /scripts                       // utility shell scripts
    docker-compose*.yml            // docker compose scripts
    run*                           // scripts to run test/demo scenarios

# Modules

The aim is to consider each module as a microservice which could (with some changes) be parallelised to scale up. Mostly these services can be run in Docker containers.

## dc-service

Data collection service which receives signals from machines (e.g. state changes) and posts them to an event stream.

This is implemented as a SpringBoot application. Kafka is used as the event stream.

## rt-service

One way signals can be used is to process them and pass them to a datastore. In this case, an RDMBS is used to represent the current state of the system.

The rt-service is implemented as a SpringBoot app which subscribes to Kafka events and writes to a MySQL database.

## query-service

We use the query-service to encapsulate queries that aggregate the data in the real-time database. Query functionality could be provided in the rt-service but it's useful to have this in its own service so that it can be scaled separately.

This is a SpringBoot app which provides a REST interface to the real-time datastore to support queries

## mes-test-data

This is a simple Java app which populates test or demo data according to pre-defined scenarios.

## query-service-nodejs

This is a version of the query service SpringBoot application written in NodeJS as a cross-reference. The query service really just encapsulates queries, executes them against the database and exposes the results over HTTP for clients. NodeJS is a lighter implementation than SpringBoot so may be more suitable for this job.

## ui-angular

This is a simple UI for the MES system written in Angular 2

## ui-vue

Another UI, written in VueJS for comparison (note: this is not finished/tested at this stage)