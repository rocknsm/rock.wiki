# ROCK (Response Operations Collection Kit)

### Features

*  **Packet Ring Buffer** via [PF_RING](http://www.ntop.org/products/packet-capture/pf_ring/).
*  **Full Packet Capture** via [Google Stenographer](https://github.com/google/stenographer).
*  **Protocol Analysis and Metadata** via [Bro](http://bro.org).
*  **Signature Based Alerting** via [Snort](http://snort.org).  _Not yet implemented_
*  **Message Queuing and Distribution** via [Apache Kafka](http://kafka.apache.org/).
*  **Message Transport** via [Logstash](https://www.elastic.co/products/logstash).
*  **Data Storage, Indexing, and Search** via [Elasticsearch](https://www.elastic.co/).
*  **Data UI and Visualization** via [Kibana](https://www.elastic.co/products/kibana).

[[img/single_architecture.png]]

### Summary 

ROCK is a collections platform, in the spirit of Network Security Monitoring, designed by members of the Missouri National Guard's Cyber Team.  It's primary focus is to provide a robust, scalable sensor platform for both enduring security monitoring and incident response missions.  The platform consists of 3 core capabilities:

1. Passive data acquisition via PF_RING and AF_PACKET, feeding systems for metadata (Bro), alerting (Snort), and capture (Stenographer).
1. A messaging layer (Kafka and Logstash) that provides flexibility in scaling the platform to meet operational needs, as well as providing some degree of data reliability in transit.
1. Reliable data storage and indexing (Elasticsearch) to support rapid retrieval and analysis of the data.


