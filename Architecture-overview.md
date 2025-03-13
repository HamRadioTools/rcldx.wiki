RCLDX is a global radio cluster system designed to aggregate and distribute real-time DX spots and radio communication data among amateur radio operators. The system leverages MQTT-based messaging and a multi-layered architecture to ensure high availability, low latency, and efficient data propagation across a distributed network of servers.

![C4 Level 1](https://github.com/jgonfsbl/rcldx/blob/dev/diagrams/rcldx_c4l1.png)

XXX

![C4 Level 2](https://github.com/jgonfsbl/rcldx/blob/dev/diagrams/rcldx_c4l2.png)

The architecture is composed of three key layers:

- Core Layer – A globally distributed network of high-performance MQTT servers (already deployed).  
- Club Layer – Regional MQTT servers operated by local clubs, connected to the core layer.  
- Client Layer – End-user clients (amateur operators) connected to club servers for real-time updates and communications.  

## High-Level Components
### Core Layer
#### Purpose:

Acts as the backbone of the system, responsible for high-speed global data distribution. Handles incoming connections from club servers and redistributes messages in real time.

#### Components:
- EMQX MQTT Servers – High-performance brokers for global message routing.  
- gRPC API – For hook-based message filtering and access control.  
- Redis Cache – For fast lookup of connection data and message state.  
- Global Load Balancer – Ensures high availability and balanced load distribution.  

#### Data Flow:
`Incoming DX spots and operational data → EMQX Broker → Filter/Process via gRPC → Redis Cache → Global Distribution`


### Club Layer
#### Purpose:
Regional servers managed by radio clubs. Connects to the core layer and distributes filtered messages to local operators. Allows localized filtering and data aggregation before sending upstream to the core layer.

#### Components:
- Mosquitto MQTT Servers – Lightweight, reliable MQTT brokers for local distribution.  
- Local Storage – To persist data temporarily if the core connection drops.  
- Access Control – Each club has a UUID4 for authentication and identity.  

#### Data Flow:
`Incoming DX spots from local stations → Mosquitto Broker → Local Filtering → Upstream to Core → Redistribute to other clubs`



### Client Layer
#### Purpose:

End-user interface for real-time DX data and cluster communication. User can report, subscribe, and manage DX spots.

#### Components:
- Mobile App (Android/iOS)
- Web Application (React/Next.js)
- Direct Connection – User client → Club Layer via MQTT (WebSocket or TCP)

#### Data Flow:
`User subscription to specific spots → Delivered in real-time → User interaction (e.g., QSO logging) → Upstream report`



