Following are some of the multiple key arguments and improvements the community should work on to resolve current issues with the cluster service:

Decentralization and scalability
* Traditional clusters like DX Spider rely on a network of connected servers with telnet or IRC-like interfaces, which can be cumbersome and not fully decentralized.
* MQTT’s publish-subscribe model allows for a more distributed architecture, where clients subscribe to specific topics and receive real-time updates without direct server dependencies.
* This makes it easier to scale by adding more nodes without needing a predefined topology.


Real-time data distribution with low overhead
* MQTT is designed for low-bandwidth, real-time messaging, making it more efficient than traditional telnet-based clusters.
* Ham radio propagation and DX spots can be instantly disseminated with minimal latency.
* Unlike traditional systems that use full message retransmission, MQTT allows clients to subscribe only to relevant information, reducing unnecessary data load.


Improved filtering & personalization
* Current cluster systems require text-based commands for filters (e.g., sh/dx 10m).
* With MQTT, clients can subscribe only to the frequencies, locations, or call signs they are interested in, reducing spam and making the system more personalized.
* Topic-based filtering (e.g., dx/10m, dx/20m/Europe, dx/KP4) ensures that operators receive relevant information.


Integration with modern systems (IoT & Web)
* Traditional clusters are not designed for API access, automation, or integration with modern software.
* MQTT can easily integrate with dashboards, web applications, mobile apps, and IoT devices.
* DX spots and propagation data could be visualized in Grafana, Home Assistant, or custom web dashboards without needing clunky software.


Security & authentication
* Older clusters have limited security mechanisms and often use open telnet ports, making them vulnerable to abuse.
* MQTT supports TLS encryption, authentication via JWT or OAuth, and access control lists (ACLs) to prevent unauthorized use.
* A federated authentication system could allow trusted hams to log in via callsign authentication (LoTW, QRZ, etc.).


Propagation tools & AI-driven insights
* Traditional clusters mostly focus on DX spotting but lack analytical tools.
* MQTT could support real-time propagation models, automatically publishing alerts when certain bands open up based on AI models and real-time reports.
* Integration with WSPR, PSK Reporter, and Reverse Beacon Network (RBN) could enhance DX spotting.


Reduced infrastructure costs
* Current cluster systems require dedicated servers with persistent TCP connections.
* An MQTT-based system could run on lightweight cloud instances or even on Raspberry Pi nodes, reducing operational costs.


Mobile & offline operation
* Many ham radio operators use mobile devices in remote areas where connectivity is unstable.
* MQTT’s “last will and testament” and retained messages can ensure they receive missed spots when they reconnect.
* A progressive web app (PWA) or mobile app could provide a seamless DX cluster experience.
