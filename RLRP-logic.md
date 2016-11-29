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
