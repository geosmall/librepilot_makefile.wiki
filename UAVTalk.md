### Introduction
UAVTalk is a highly efficient, extremely flexible and completely open binary protocol designed specifically for communication with UAVs. It is licensed under the Creative Commons BY-SA license so it can be implemented in commercial as well as Free software.

The UAVTalk Protocol uses the concept of telemetry objects, this object orientation makes the protocol extremely flexible and scalable. The object based design also allows the protocol to be optimised for low speed telemetry channels but conversely can also be configured for rapid update times and large object payloads for high bandwidth links.

The protocol is channel independent since it is expected that it will be used over a variety of wireless modems and channels. All channels are expected to support bi-directional communication. Although many channels will be half-duplex , full-duplex operation will be emulated in most cases (e.g. Xbee modems are half-duplex over the wireless channel but behave as full duplex over the serial link). The downlink will support telemetry messages containing GPS, leveler, navigation and other information that is needed by the GCS. The uplink will be used to control the autopilot, limited access to the SD memory will also be given for updating flight-plans, settings and possibly plug-ins. Some precautions will need to be taken to avoid transferring large files or possibly limiting some commands during flight.

To support a variety of data objects, the low level protocol is not aware of the structure of the data transmitted. Packing, unpacking and interpretation of the data is handled by the upper layers. The diagram below shows the structure of the protocol and it is described in more detail in the following sections.

![](https://librepilot.atlassian.net/wiki/download/attachments/8552471/UAVTalkPicture.png?version=1&modificationDate=1447577838561&cacheVersion=1&api=v2)

### The UAVTalk Protocol
The UAVTalk protocol implements the low level communication between the GCS and the autopilot. It simply provides the transport of the data structures defined by the UAVObjects. To make the addition of UAVObjects easier, the UAVTalk protocol does not need to know the details of the data structure as this is handled by the UAVObject instead. UAVTalk is only responsible of sending byte arrays and routing received byte arrays to the correct object for unpacking.

| Message part | Field | Length (bytes) | Value |
| ----------- | ---- | ------------- | :---- |
| | Sync Val | 1 | 0x3C |
| | Message Type | 1 | Lower nibble means the kind of message:<br /> <ul><li>0x0 Object Data (OBJ)</li> <li>0x1 Object request (OBJ_REQ)</li> <li>0x2 Object with acknowledge request (OBJ_ACK)</li> <li>0x3 Acknowledge (ACK)</li><li>0x4 Negative-Acknowledge (NACK)</li></ul> Higher nibble has the following meaning:<br /><ul><li>bits 5-7 Protocol version ( current version is 2, 0x20)</li> <li>bit 8 (0x80) indicates a timestamped message</li></ul>|
| | Length | 2 | Not needed since object ID predicts this but needed for blind parsing.<br />Length of header and data, not checksum.|