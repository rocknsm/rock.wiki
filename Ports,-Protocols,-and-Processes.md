## What runs where, and why...


### Bro
*  **Processes:**   Ran as root, and all out of `/opt/bro`.
*  **Ports/Protocols:**  **47761-&infin;|TCP:** Ports are allocated for the manager, worker, and proxy processes.  This count is elastic depending on configuration.
*  **Interface(s):** Bro collects on the monitor interface via PF_RING, and all other services are tied to "0.0.0.0".

### Zookeeper

### Kafka


