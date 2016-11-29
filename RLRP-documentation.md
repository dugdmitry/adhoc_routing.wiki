# Introduction

This is a documentation page for RLRP – Reinforcement Learning Routing Protocol. RLRP is a multi-hop routing protocol for wireless and wired ad hoc networks with either static or dynamic topologies. Such protocols are used in various communication scenarios, where a task is given to deliver messages from one side of the multi-hop network to the other side (typically, a gateway or some inner node). Those scenarios include sensor networks, mesh networks, static outdoor networks, mobile ad hoc networks (MANET), vehicular ad hoc networks (VANET) and so on.

The protocol relies on Linux TCP/IP stack, since all the communication between the protocol’s instances is built upon Linux socket interfaces, in particular, on the raw sockets. However, it is independent from the upper layers (L4 and upper applications), as well as from the lower layers – L2 and L1. This makes the protocol independent from upcoming application traffic, as well as from an underlying link connectivity, which can be based, for example, on: 802.11 ad-hoc MAC, 802.15.4, PLC, RF interface, and so on, as long as one has necessary support from the Linux networking stack. In addition, since the protocol is written purely on Python 2.7.x, there must be a relevant python-interpreter available as well.

Strictly speaking, the RLRP is a protocol of layer 3 (L3), so its main functionality is in the packet routing, which includes algorithms for finding a path to a given destination node, maintaining the paths in actual state, as well as performing a packet forwarding towards a destination in the most optimal way possible. Moreover, the protocol has its own header for both user data packets (broadcast and unicast) and self-generated service messages, which is being inserted between the L2 and L3 (typically, IPv4 or IPv6) headers of the original packet, coming from the upper application layer.

This documentation consists of two main parts – the protocol’s detailed description of its working principle, as well a comparison with some other ad hoc protocols, currently being used. The second part describes the programming implementation of the protocol itself – a program structure, main modules, and logical schemes behind them.

# RLRP logic

The RLRP, like any other protocol for ad hoc multi-hop routing, in general, is based on two operational modes – first mode is called “path (route) discovery” and is initiated if a node has no information about the route to the given destination whatsoever. This mode, as was mentioned earlier, can be implemented either in “reactive” or “proactive” way. The second operational mode can be called as “packet forwarding” mode, and this mode is initiated when a node does know the route to the given destination. In such “packet forwarding” mode, a node, basically, has to select the most optimal route to the destination from a given set of neighbors, i.e., to choose the most efficient “next hop neighbor” for the data packets with the same destination address.

The RLRP employs “reactive” approach in the “path discovery” mode – a node broadcasts a Route Request (RREQ) message to the network, and the destination node, after having received the RREQ, answers with broadcasting a Route Reply (RREP) back to the source node. In that way, all the intermediate nodes which took part in RREQ/RREP message exchange, get the information about the paths to the source/destination nodes (see Fig.2).

In the case if a node does know a path to destination, a “packet forwarding” mode is activated, and the node must choose a next-hop neighbor from the set of direct neighbors to forward the data packets to. This is the most crucial part in the task of data routing, since it defines how packets are being forwarded to destination, i.e., how good are links along the path, what is a packet loss probability along the path, and so on.

This “packet forwarding” mode has completely novel approach, which is different from any other existing ad hoc routing protocols schemes. The main difference lies in a concept of a routing table. All conventional and most popular ad hoc protocols mentioned earlier (AODV, DSR, OLSR, B.A.T.M.A.N.) rely on a traditional routing table, which has three main fields: <DST ADDRESS><NEXT HOP ADDRESS><METRIC>, where “dst address” is usually an address from the L3 layer (IPv4 or IPv6), “next hop address” – is the L3 address of a direct node, where a packet should be retransmitted to, and “metric” – is some value which defines a selection criteria of the specific table entry, which is usually represented as a number of hops (hop count) value. Logically, the fewer number of hops is, the better the chosen route. This logic is true in general, but, being applied to highly dynamic wireless ad hoc topologies, fails and can lead to unoptimized route selection.

Unlike the traditional ad hoc routing protocols, the RLRP has a different concept of a routing table. The routing table here contains all possible direct neighbors (actions) to the given destination address and their corresponding “weights”, which define probabilities of choosing this particular neighbor direction. The entries in such route table are represented as:

DST_ADDRESS_1: {NEIGHBOR_1 : w_1, …, NEIGHBOR_n : w_n}

............................................................................................................

DST_ADDRESS_N: {NEIGHBOR_1 : w_1, …, NEIGHBOR_n : w_n}

Path discovery and packet forwarding logic used in RLRP are described in more detail in subsequent sections.

## Path discovery logic

Path discovery logic, used in RLRP, is based on “reactive” path discovery approach (see [Related Work](https://github.com/dugdmitry/adhoc_routing/wiki/Multi-hop-routing-principles-in-ad-hoc-networks) page), which is triggered when a node has no information about a route to destination, or such information has gone from the actual state (e.g., route expiry timeout has been reached). The node broadcasts a Route Request (RREQ) message to its direct neighbors, and the neighbors re-broadcast this RREQ further into the network. This broadcast technique is often called “flooding”, since the RREQ is basically being forwarded to every node in a network, until either the broadcast TTL (time-to-live) counter is reached, or a duplicate RREQ is received by a node which has already sent this RREQ previously. In such a way, every node in the network, which took part in the RREQ retransmission, update its own routing table with an actual information about the route towards the RREQ’s source address (to the address of the originating node).

In a similar way, when a destination node eventually receives the RREQ, it broadcasts back a Route Reply (RREP) message through the network. In this case, again, all the intermediate nodes which take part in the RREP retransmission, update their route table with an actual information about the route to this destination node. Finally, when the originating (source) node receives the RREP, the entire network is already aware about the actual routes towards both the source node and the destination node. The path discovery procedure ends on this, and the corresponding “packet forwarding” phase can be initiated in order to transmit data packets from the upper application towards the destination address. This process is illustrated on Fig.2.

![RREQ/RREP message broadcast](images/fig2.png)

Figure 2: RREQ and RREP message broadcast from the source and the destination node, respectively


