RCLDX consists of three layers:

1️⃣ Core Layer – Three globally distributed MQTT cluster servers, interconnecting all club nodes.  
2️⃣ Club Layer – Independent Mosquitto MQTT servers, connected to the core, managing club-specific activity.  
3️⃣ Operator Layer – Ham radio operators and automated systems connected to the club level servers for publication and subscription. Spots are published on club servers, relayed to the core, and then redistributed globally. A filtering mechanism prevents unnecessary data from overloading the system.  


