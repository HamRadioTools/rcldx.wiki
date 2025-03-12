To optimize filtering and data propagation, RCLDX follows a strict hierarchical topic structure that classifies data into regional, global, special and messaging scopes. Each scope has a predefined topic structure that should be respected in order to avoid data to be discarded by the cluster servers.

# Regional topics
Regional topis are the basic data type and is defined as a regional container with specific data that as-is is relevant and requires no further filtering and, at the same time, causes minor or no cluster noise. The format is:

`rcldx/{region}/{ham_or_club}/{message_type}/{callsign}/{band}`  

The most important example on this type of regional format is the generic spot announcement, where i.e. DL3FDT is reported on 20m by EA1HET.

* **DX spot announcement**:  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/spot.json) `rcldx/emea/ea1het/spot/dl3fdt/20m`


# Global topics
Global topics are meant to spread with less or no filters on the cluster network. It’s format is:

`rcldx/global/{type}/{class}/{callsign}/{band}` 

Activities that classify well on global are contest, RBN and WSPR:

* **Contest spot**: Example for a Contest QSO report for CQ WW SSB.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/contest.json) `rcldx/global/contest/spot/py2zpx/20m`

* **Reverse Beacon Network (RBN) spot**: Example for a CW Skimmer report for PY2ZPX on 10m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/rbn.json) `rcldx/global/rbn/spot/py2zpx/10m`

* **WSPR spot**: Example for a WSPR spot.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/wspr.json) `rcldx/global/wspr/spot/py2zpx/30m`


# Special topics
Special topics are meant to hold activities that despite being in esence regional can potentially spread globally and, for that reason, should be treated as special. Their format are:

`rcldx/special/{type}/{callsign}/{band}`


* **DXpedition spot**: Example for a Rare DXpedition spot for 3Y0J on 15m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/dxped.json) `rcldx/special/dxped/3y0j/15m`

* **IOTA spot**: Example for a IOTA spot for 3Y0J on 15m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/iota.json) `rcldx/special/iota/3y0j/15m`

* **POTA spot**: Example for a POTA spot for 3Y0J on 15m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/pota.json) `rcldx/special/pota/3y0j/15m``

* **SOTA spot**: Example for a SOTA spot for 3Y0J on 15m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/sota.json) `rcldx/special/sota/3y0j/15m``

* **Satellite spot**: Example for a satellite contact on RS-44.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/sat.json) `rcldx/special/sat/rs44/vhf``

* **LoRa spot**: Example for a LoRa spot published for DL3FDT.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/lora.json) `rcldx/special/lora/spot/dl3fdt/20m`


# Messaging topics
Message topics are meant to notify others on relevant and/or particular information or details. This notification can be broad (to all) or narrow (to one, like in a 1:1 chat). The operator and the club server managers should be conscious of this use and/or abuse. This is the format:

`rcldx/message/{opt_field_1}/{opt_field_2}/{opt_field_3}` , were {opt_field_1}, {opt_field_2} and {opt_field_3} are optional fields.


* **Propagation Alert**: Example for an E-Skip opening detected on 6m.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/propagation.json) `rcldx/message/propagation/alert/6m`

* **Chat Message**: Example for a General chat message for all users.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/chat.json) `rcldx/message/chat`

* **Private Message**: Example for a Direct message between two stations.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/chat1to1.json) `rcldx/message/chat/1to1`

* **System Event Message**: Example for a message sent by ClusterDX administrators.  
    [[payload]](https://github.com/jgonfsbl/rcldx/blob/dev/specs-json/system.json) `rcldx/message/system/event`
