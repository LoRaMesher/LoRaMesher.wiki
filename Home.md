# LoRaMesher Wiki
## LoRa mesh network library for embedded devices


## Projects that use LoRaMesher

### LoRa mesh network monitor

In the LoRa mesh network monitor, LoRaMesher nodes send periodically monitoring data about their status. The data is collected by MQTT. The visualization on a Web site in Internet shows the network topology. Clicking on any device provides more detailed information.
The extension of the LoRaMesher library that implements the monitoring application can be found in this [git repository](https://github.com/llorenc/LoRaChatRT).
The University of Catalonia (UPC) in Barcelona runs a [demonstrator](https://dsg.ac.upc.edu/loraupc/index.php) of the monitor. 

### LoRaChat

LoRaChat is a middleware for an advanced network service on top of LoRaMesher. LoRaChat is the layer that enables to run several applications on a LoRaMesher node. With LoRaChat, messages are routed to the specific application that is its destination. Applications can communicate bidirectionally both within the LoRa mesh network and, over MQTT, with applications in the Internet. LoRaChat is available in this [git repository](https://github.com/Jaimi5/LoRaChat). 

### Monitoring and Query

Services in the Internet that obtain information about LoRaMesher nodes.
Usage information and source is in this [git repository](https://github.com/gitJackG/Cross-Network-LoRaMesher).

### Traceroute

An experimental Traceroute tool to evaluate the effect of routing metrics of LoRaMesher.
Source is in this [git repository](https://github.com/marcelca02/LoRaMesher_Protocol_Evaluation).


