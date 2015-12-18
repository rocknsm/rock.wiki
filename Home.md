# ROCK (Response Operations Collection Kit)

### Summary 

ROCK is a collections platform, in the spirit of Network Security Monitoring, designed by members of the Missouri National Guard's Cyber Team.  It's primary focus is to provide a robust, scalable sensor platform for both enduring security monitoring and incident response missions.  The platform consists of 3 core capabilities:

1. Passive data acquisition via PF_RING and AF_PACKET, feeding systems for metadata (Bro), alerting (Snort), and capture (Stenographer).
1. A messaging layer (kafka and logstash) that provides flexibility in scaling the platform to meet operational needs, as well as providing some degree of data reliability in transit.
1. Reliable data storage and indexing (Elasticsearch) to support rapid retrieval and analysis of the data.

[[img/single_architecture.png]]

### Features

