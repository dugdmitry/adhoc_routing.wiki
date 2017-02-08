
# Programming Implementation of RLRP

This section describes a programming implementation side of the RLRP routing scheme, including the service messages headers, their format and location in the IP stack, broadcast and unicast packet transmission operation, custom ARQ scheme for service and data packets, as well as a description of the main threads for receiving the data from the application and network interfaces.

More detailed code-related documentation is available in Doxygen:
>[https://dugdmitry.github.io/adhoc_routing/](https://dugdmitry.github.io/adhoc_routing/)

## Network interfaces

The RLRP provides two network interfaces for communication with both local application (which generates UDP/TCP traffic into the ad hoc network) and physical network for communication with the neighboring ad hoc nodes.
The first interface is being initialized every time the RLRP daemon `adhocd` starts, and presents a standard Linux virtual `tun` network interface, named as `adhoc0` by default. After IPv4 or IPv6 address assignment is done, the host network applications can start the communication by sending the packets to the virtual `adhoc0` interface. See the simple `ping` example in the `README` file.
The seconds interface is used for actual frame transmission to the real network, therefore, this interface should be enabled and be available prior the RLRP daemon initialization. This could be any physical network interface available for the network communication with the neighboring nodes, such as `eth0`, `wlan0`, `bt0`, etc.

In the most abstract way, the RLRP receives the packets from the application via virtual `adhoc0` interface, process them according to its destination address, inserts the RLRP header inside the packet, and sends it further to the physical network interface (i.e., `wlan0`). On the other end of the network, the destination node eventually receives the frame with RLRP header, process it, and sends it up to the application. The RLRP header is being inserted in all the packets coming from the virtual interface, and, exclude the header when the packets go back to the application, respectively. The RLRP header is located between L2 and L3 layers of the actual packet, as it is illustrated on the Figure 3. The actual size of RLRP header varies from the type of message being currently processed, i.e. unicast/broadcast data packets, or service messages. More detailed description RLRP header for each type of packets is presented in section “List of RLRP headers”.

![RLRP header](images/fig5.png)

## Broadcast application packets handling

In many situations, the network applications can broadcast its data packets to the network, such as “broadcast ping”, IGMP broadcasts for streaming purposes, IPv6 auto-search, ARP, DHCP queries, and so on. Unlike the unicast data packets which are being processed by the main logic of RLRP described in [RLRP logic](https://github.com/dugdmitry/adhoc_routing/wiki/RLRP-logic) page, the broadcast packets actually do not need to be “routed” in the network in a traditional end-to-end way, since they explicitly do not have any specific destination, rather the subset (in case of multicast) or the entire set of nodes in the network by means of broadcasting towards the directly connected nodes. In that sense, there is no point in enabling the end-to-end routing logic such as RLRP for multicast/broadcast packets, especially considering the fact that it would create an enormous network congestion due to constant RREQ/RREP re-broadcasting for every broadcast/multicast packet being propagated.

In order to properly handle IPv4/IPv6 broadcast and multicast packets coming from the application (from the `adhoc0` virtual interface), the RLRP detects whether a particular packets are the multicast/broadcast ones, and, if yes, inserts the broadcast RLRP header into the packets and just broadcast them further to all directly connected nodes. The level of network congestion caused by the retransmission of the broadcast/multicast packets, is controlled with the `max_broadcast_ttl` value within the RLRP header. The default `max_broadcast_ttl` is set to 1, which means that each broadcast/multicast packet will be re-broadcasted by RLRP only once.

## Neighbor discovery procedure

This logic is implemented in `NeighborDiscovery` module. Neighbor discovery procedure in RLRP is responsible for maintaining an up-to-date information of the current list of directly connected neighbors. This is done by broadcasting special `HELLO` service messages into the network in the periodic time intervals, equaled to 2 seconds, by default. This means, that the route information concerning the direct neighbors will be updated each 2 seconds on every RLRP-enabled node. If the neighbor disappears from the direct proximity – the corresponding route table entry is deleted, and, respectively, a new entry is added each time a new direct neighbor appears nearby. This procedure ensures that the actual state of the part of network topology near the node is always actual, which decrease a probability of false route detection due to out-of-date route information.

Obviously, the lower the update interval the more “actual” the route information is, however, a too low update interval value can cause many redundant broadcast messages congestion within the network, decreasing an overall network performance. This update interval parameter in RLRP is called `broadcast_interval` and equal to 2 seconds, by default. However, this interval should be very adjustable to the specific network the RLRP is running on, considering the network’s overall dynamic in changes of topology, link connection reliability and so on.

## ARQ link mechanism

The RLRP uses its own ARQ link mechanism, implemented in `ArqHandler` module, for reliably delivering some of its services message as well as the unicast data packets (optionally) over the link. It becomes useful in wireless ad hoc networks with high values of packet link loss probabilities, since it ensures a reliable delivery of service messages during crucial types of RLRP operation, such as path discovery, where RREQs and RREPs are being propagated reliably using the ARQ module, which minimizes the possibility of path discovery failure at the first stage before actual data packet transmission. In other words, this ARQ mechanism provides a "link" transmission reliability, but not the connection-oriented type of reliability which is usually provided, e.g. by TCP transport protocol.

Optionally, the RLRP ARQ link mechanism can be enabled for the usual unicast data packets (for both TCP and UDP) for increasing a link transmission reliability, which will decrease an overall “connection reliability” at the end. Enabling the ARQ for unicast data packets will decrease packet losses over the links and, therefore, increase usability of some applications, such as SSH sessions. For sure, the overall packet delay and jitter will increase in such case, but the TCP operation (where SSH is based on) will improve gradually, since the packets will hardly be lost over the connection. So, this scheme makes sense to be applied especially for TCP-based applications used in a very lossy wireless networks with quite high RTT values.

Current implementation of ARQ provides a possibility to be applied for the specific types of unicast data packets by explicitly triggering the `ENABLE_ARQ` flag in the `conf.py` configuration file, as well as defining the data packet types to be processed by link ARQ in `ARQ_LIST` in a form:
>{UDP/TCP: {port numbers}}

## List of RLRP headers

In this section, a list of all 10 currently implemented RLRP header types is presented, containing a format with each field description, header size and purpose. The programming implementation of the RLRP headers can be found in `Messages` module, where the messages (headers) are described as `Ctype` Python classes with pre-defined fields, depending on a message type.

Table 1 contains a full list of the messages types:

| Type ID                   | Header Name | Length, Bytes | Description |
|  :---:                    |    :---:    |     :---:     |    :---:    |
| 0 | Unicast Header        | 4           | Unicast data packet from the user   |
| 1 | Broadcast Header      | 4           | Broadcast data packet from the user |
| 2 | RREQ4 Header          | 12          | Route Request service message for IPv4 destination |
| 3 | RREQ6 Header          | 36          | Route Request service message for IPv6 destination |
| 4 | RREP4 Header          | 12          | Route Reply service message for IPv4 destination |
| 5 | RREP6 Header          | 36          | Route Reply service message for IPv6 destination |
| 6 | Hello Header          | 4 ~ 56      | Hello service message |
| 7 | Ack Header            | 8           | ACK service message for reliable transmission |
| 8 | Reward Header         | 8           | Reward service message |
| 9 | Reliable Data Header  | 4           | Unicast data packet which is transmitted using ARQ |

In the following tables, each RLRP header is described in more detail, containing the structure of data fields with names, sizes and description.

### Unicast Header format

|                  |                       |                                     |                             |
|------------------|-----------------------|-------------------------------------|-----------------------------|
| __Field Name:__  | TYPE                  | ID                                  | HOP_COUNT                   |
| __Size, bits:__  | 4                     | 20                                  | 8                           |
| __Description:__ | Type ID of the header | Unique packet ID of the data packet | Current traversed hop count |

### Broadcast Header format

|                  |                       |                                     |                                           |
|------------------|-----------------------|-------------------------------------|-------------------------------------------|
| __Field Name:__  | TYPE                  | ID                                  | BROADCAST_TTL                             |
| __Size, bits:__  | 4                     | 20                                  | 8                                         |
| __Description:__ | Type ID of the header | Unique packet ID of the data packet | Current TTL value of the broadcast packet |

### RREQ4 Header format

|                  |                       |                                     |                             |                     |                          |
|------------------|-----------------------|-------------------------------------|-----------------------------|---------------------|--------------------------|
| __Field Name:__  | TYPE                  | ID                                  | HOP_COUNT                   | SRC_IP              | DST_IP                   |
| __Size, bits:__  | 4                     | 20                                  | 8                           | 32                  | 32                       |
| __Description:__ | Type ID of the header | Unique ID of the service message | Current traversed hop count | IPv4 source address | IPv4 destination address |

### RREQ6 Header format

|                  |                       |                                     |                             |                     |                          |
|------------------|-----------------------|-------------------------------------|-----------------------------|---------------------|--------------------------|
| __Field Name:__  | TYPE                  | ID                                  | HOP_COUNT                   | SRC_IP              | DST_IP                   |
| __Size, bits:__  | 4                     | 20                                  | 8                           | 128<sup>*</sup>     | 128<sup>*</sup>          |
| __Description:__ | Type ID of the header | Unique ID of the service message | Current traversed hop count | IPv6 source address | IPv6 destination address |

### RREP4 Header format

|                  |                       |                                  |                             |                     |                          |
|------------------|-----------------------|----------------------------------|-----------------------------|---------------------|--------------------------|
| __Field Name:__  | TYPE                  | ID                               | HOP_COUNT                   | SRC_IP              | DST_IP                   |
| __Size, bits:__  | 4                     | 20                               | 8                           | 32                  | 32                       |
| __Description:__ | Type ID of the header | Unique ID of the service message | Current traversed hop count | IPv4 source address | IPv4 destination address |

### RREP6 Header format

|                  |                       |                                     |                             |                     |                          |
|------------------|-----------------------|-------------------------------------|-----------------------------|---------------------|--------------------------|
| __Field Name:__  | TYPE                  | ID                                  | HOP_COUNT                   | SRC_IP              | DST_IP                   |
| __Size, bits:__  | 4                     | 20                                  | 8                           | 128<sup>*</sup>     | 128<sup>*</sup>          |
| __Description:__ | Type ID of the header | Unique ID of the service message | Current traversed hop count | IPv6 source address | IPv6 destination address |

<sup>*</sup> - in current implementation, the 128-bit fields are actually presented as sequences of four 32-bit CType structures (see `Messages.py` module for more details).

### Hello Header format

|                  |                       |                                           |                                           |                               |                                           |                          |                             |                             |                             |
|------------------|-----------------------|-------------------------------------------|-------------------------------------------|-------------------------------|-------------------------------------------|--------------------------|-----------------------------|-----------------------------|-----------------------------|
| __Field Name:__  | TYPE                  | IPV4_COUNT                                | IPV6_COUNT                                | TX_COUNT                      | GW_MODE                                   | IPV4_ADDRESS             | IPV6_ADDRESS_1              | IPV6_ADDRESS_2              | IPV6_ADDRESS_3              |
| __Size, bits:__  | 4                     | 1                                         | 2                                         | 24                            | 1                                         | 32                       | 128                         | 128                         | 128                         |
| __Description:__ | Type ID of the header | Number of assigned IPv4 addresses (1 max) | Number of assigned IPv6 addresses (3 max) | Number of frame re-broadcasts | Indicates if a node works in Gateway Mode | IPv4 address (if exists) | IPv6 address #1 (if exists) | IPv6 address #2 (if exists) | IPv6 address #3 (if exists) |

_Important notice:_ Actual header size of **Hello Header** varies from 4 to 56 bytes, depending on the number of IPv4 and IPv6 addresses simultaneously assigned to a node's network interface.

### Ack Header format

|                  |                       |                                  |                                           |                                                   |
|------------------|-----------------------|----------------------------------|-------------------------------------------|---------------------------------------------------|
| __Field Name:__  | TYPE                  | ID                               | TX_COUNT                                  | MSG_HASH                                          |
| __Size, bits:__  | 4                     | 20                               | 28                                        | 32                                                |
| __Description:__ | Type ID of the header | Unique ID of the service message | Retransmission counter of the ACK message | ID of the data/service packet this ACK belongs to |

### Reward Header format

|                  |                       |                                  |                                                        |                                        |                                           |
|------------------|-----------------------|----------------------------------|--------------------------------------------------------|----------------------------------------|-------------------------------------------|
| __Field Name:__  | TYPE                  | ID                               | NEG_REWARD_FLAG                                        | REWARD_VALUE                           | MSG_HASH                                  |
| __Size, bits:__  | 4                     | 20                               | 1                                                      | 7                                      | 32                                        |
| __Description:__ | Type ID of the header | Unique ID of the service message | Check whether the reward value is negative or positive | Absolute value of the estimated reward | ID of the data packet this ACK belongs to |

### Reliable Data Header format

|                  |                       |                                     |                             |
|------------------|-----------------------|-------------------------------------|-----------------------------|
| __Field Name:__  | TYPE                  | ID                                  | HOP_COUNT                   |
| __Size, bits:__  | 4                     | 20                                  | 8                           |
| __Description:__ | Type ID of the header | Unique packet ID of the data packet | Current traversed hop count |


