### Fixes etc.

* Tidy docker-compose.yml (use of entrypoint + command)
* Run mes-test-data and the UI applications in Docker containers to avoid the requirement for Java/NodeJS/Angular

### New Features and Ideas

* Try out Kafka Streams to stream events directly to real-time app. May require events to be processed and posted back to Kafka as summaries
* Host on AWS
* Experiment with AWS IOT services
* Add a rules services
* Add a history service for longer-term data storage and query