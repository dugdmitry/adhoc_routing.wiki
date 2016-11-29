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

## Packet forwarding logic

Packet forwarding logic in RLRP is based on the Reinforcement Learning [8, 9] technique of the Machine Learning. In general, it can be described as the following. There is an “agent” entity, which has some set of “actions” the agent can choose from. Each action is associated with some “estimation value” which basically tells the agent “how good is this action” if this action will be chosen/triggered. Those estimation values are being dynamically modified during the interaction process, when the agent chooses some action, and receives some “reward” from it. This reward value plays a crucial role, since it directly influences the corresponding estimation value of this action – in general, the lower the estimation value is, the lower the probability of choosing this action. This is the basis of the Reinforcement Learning approach, which is also often described as “N-armed bandit task”, as an application example. This application example is presented in the next section.

### N-armed bandit task

As a general and most frequent example, describing a logic behind the Reinforcement Learning, an “N-armed bandit” task is used. The “N-armed bandit” task establishes a goal to retrieve a maximal amount of reward from the N-armed bandit machine used in gambling houses, where the “N-arm” is some reasonable number of levers the machine can have (1, 2, 5, 10, etc. number of levers). A player can select one “arm” (lever) from all available ones and pull it, in order to get the winning points/reward. In R.Sutton’s “Reinforcement Learning: An Introduction” book [8], a “play” is defined as an event when the player pulls the lever, and the outcome of this event is defined as “reward”. So, the task is to maximize the expected total reward over some number of plays, or the action selections.

As a maximization parameter, an “estimation value Q” is used, which, in general, is calculated as:

Qk+1 = Qk + r * [ rk+1 - Qk ], where:

Qk+1 – the expected estimation value for the action;

Qk – the estimation value of this action on the last event;

rk+1 – the reward value obtained;

So, in the end, we end up with a set of available actions, and their corresponding estimation values. All of this can be represented as Python dictionary data structure:

{A1 : Q1, … , An, Qn}, where:

A – the available action (i.e., the lever number of the N-armed bandit);

Q – current estimation value of this action;

There are many “selection methods”, based on which, the action decision can be made. It can be a simple “greedy” method, which always selects an action with the maximal estimation value, or it could be some more sophisticated methods, based on some “spreading criteria” of the estimation values, such as Gibbs-Boltzmann distribution. Figure 3 shows a distribution of optimal selection ratio with e-greedy selection method over 1000 plays for 10-armed bandit, averaged by 2000 tasks.

Nevertheless, the main logic of the Reinforcement Learning persists – there is an action which is being chosen from some sets of actions and there is a feedback in a form of reward on the chosen action, which modifies some selection criteria (estimation value) for this action in the future.

![e-greedy method performance](images/fig3_new.png)

Figure 3: Average performance of e-greedy action-value methods on the 10-armed testbed. These data are averages over 2000 tasks

## RL application to the routing task

Now, the Reinforcement Learning concept can be aligned with the packet forwarding logic of RLRP. In terms of a routing problem in general, this can be translated as:
for each destination address:

* source node → agent
* direct neighbors of the source node → set of actions A
* route table → set of estimation values Q
* node sends a packet to the selected neighbor → action is selected and triggered
* received ACK messages from the chosen neighbor → received reward value

When a node, with a packet to a destination address, selects a “next hop node” from the list of its direct neighbors and sends the packet there, it then waits for an Acknowledgement (ACK) message from this neighbor, which contains some reward value for choosing this neighbor. There are three possible outcomes which can happen during this transmission phase:

1. The data packet or the ACK is lost during the transmission:

   In this case, the sending node will not receive the ACK, so it will automatically assign some negative reward value for the chosen action. This is reasonable, because if the packet or the ACK are being constantly lost while being sent to the particular neighbor, this means that either the node has gone offline, or the node has gone out of the transmission range while moving, or the wireless link has become too unreliable (due to various reasons related to wireless transmission problems), or the node is too overloaded with incoming traffic.

   In any case, it makes sense to lower the probability of choosing this particular neighbor for transmitting this data packets with the given destination address. This is done by assigning a negative reward value to the corresponding entry in the route table.

2. The ACK is received with low reward value:

   This means, that the neighbor which has received the data packet, does have a path to the destination, but this path is either not optimal in length (too many hops), or the further links quality is bad. So, the node will slowly decrease the estimation value for this particular choice in the long run, raising the probabilities of choosing the other neighbors.

3. The ACK is received with high reward value:

   If the received ACK contains high reward value, it means that this neighbor has a good path to the destination, so it might be preferred as a good forwarding decision. While sending the packets to such neighbor and getting back the ACKs with high rewards, the overall estimation value of this neighbor will increase in a long run, therefore, the probability of choosing this action will increase, providing a good data routing on this link.

### Initial estimation values distribution

Since the estimation values play an important role in a packet forwarding decision, an initial assigning procedure of those values becomes crucial. On a zero-stage, when a source node has no route information towards a destination node, its estimation values towards the destination address are set to 0. The available range of estimated values is defined as: [0, 100].

Then, the “path discovery” procedure is triggered with RREQ/RREP messages broadcasts. While the messages are being propagated through the network, each node, which has received RREQ and RREP messages, updates the route table with the estimation values, calculated as:

Qn = 100 / Nhops,											(1)

where:

Qn – estimation value for destination IP towards neighbor N;

Nhops – number of hops a RREQ or RREP message has traversed from the source and destination node, respectively.

Thus, when the path discovery procedure ends, all the nodes, including the source and the destination, have the updated estimation values towards the destination address as well as towards the source address. Considering the formula above, the estimation values are distributed based on the “hop distance” from the source/destination. In that way, shorter routes, initially, get a higher probability to be exploited. However, this situation can be changed during a packet transmission stage, since the shortest route is not always the optimal one in terms of packet loss ratio, delay, throughput, and so on. This network changes are being constantly monitored by the ACK messages feedback – the worse the link is, the lower selection probability it eventually gets.
Here is a step-by-step example of the initial estimation values distribution, triggered from the RREQ broadcast, illustrated on the Fig.2:

**Step 1:**

The source node generates the RREQ towards the destination node and broadcasts it to its direct neighbors: nodes 2 and 5.

Therefore, nodes 2 and 5 receive the RREQ and update their route table with the initial estimation values, according to the Formula (1):

Node 2: {DST_IPNODE_1 : {MACNODE_1 : 100.0}}

Node 5: {DST_IPNODE_1 : {MACNODE_1 : 100.0}}

**Step 2:**

After receiving and processing the RREQ, the nodes 2 and 5 broadcast them to their direct neighbors – nodes 1, 3 and 6.

It is important to notice, that, starting from this step, the nodes in the network can receive several identical RREQ messages, since their next neighbors will broadcast them back, as it’s shown on the step 2 on Fig.2, where node 1 receives back the same RREQ from nodes 2 and 5. The other reason of receiving multiple identical RREQs (or RREPs) is that some nodes could have the same direct neighbors, as shown at the same Fig.2 on the step 2, where nodes 2 and 5 have one mutual direct node – the node 6.

When a duplicate RREQ (or RREP) is received by a node for whatever the reason, the node drops the message without processing and broadcasting it any further, so the network is prevented from infinite overflowing with broadcast service messages.

Thus, only the nodes 3 and 6 update their route table, according to the Formula (1):

Node 3: {DST_IPNODE_1 : {MACNODE_2 : 50.0}}

Node 6: {DST_IPNODE_1 : {MACNODE_2 : 50.0, MACNODE_5: 50.0}}

**Step 3:**

Nodes 3 and 6 broadcast the RREQ further. The nodes 4 and 7 update their route table this time:

Node 4: {DST_IPNODE_1 : {MACNODE_3 : 33.3}}

Node 7: {DST_IPNODE_1 : {MACNODE_3 : 33.3, MACNODE_6: 33.3}}

**Step 4:**

Finally, the destination node 8 receives the RREQ from nodes 4 and 7, so it updates its routing information as:

Node 8: {DST_IPNODE_1 : {MACNODE_4 : 25.0, MACNODE_7: 25.0}}

By completing the step 4, the RREQ broadcasting operation is finished. As a result, all the intermediate nodes, including the destination node, have obtained the corresponding routing information towards the source node IP address, by assigning the estimation values toward different neighbors.

In order to finish the path discovery procedure, a destination node should broadcast the RREP back to the source node. This operation is identical to the RREQ broadcast operation, but in this case, the nodes will get the route to the destination node. In short, the updates will be propagated as this (the right side of Fig.2):

**Step 1:**

Node 4: {DST_IPNODE_8 : {MACNODE_8 : 100.0}}

Node 7: {DST_IPNODE_8 : {MACNODE_8 : 100.0}}

**Step 2:**

Node 3: {DST_IPNODE_8 : {MACNODE_4 : 50.0, MACNODE_7: 50.0}}

Node 6: {DST_IPNODE_8 : {MACNODE_7 : 50.0}}

**Step 3:**

Node 2: {DST_IPNODE_8 : {MACNODE_3 : 33.3, MACNODE_6: 33.3}}

Node 5: {DST_IPNODE_8 : {MACNODE_6 : 33.3}}

**Step 4:**

Node 8: {DST_IPNODE_8 : {MACNODE_2 : 25.0, MACNODE_5: 25.0}}

When the RREP reaches the source node, the path discovery procedure for this source-destination pair is finished. As a result, all intermediate nodes have obtained the routing information towards both source and destination nodes, so there is no need for future path discovery procedures aimed to this particular nodes as long as the network topology or wireless transmission conditions stay the same. Although, the network topology or the transmission conditions can dynamically change its properties during the data transmission, the RLRP should overcome such problems by dynamically adjusting the data routes, relying on the RL-like packet forwarding operation. This mechanism is explained in the next section.

### Estimation values updates via ACK feedback

When a node already has a route information to the given destination, or has just obtained it from the recent path discovery procedure, it should decide and select a next-hop node (from its list of direct neighbors) where a packet will be sent to. This decision, as it has been described earlier, depends on current estimation values (weights) of the direct neighbors towards the given destination. When a next-hop node is selected and the packet is sent to it, the sending node then waits for the corresponding ACK message, which contains meta-information about the received packet, and the reward value for choosing this neighbor. A general “packet-ACK” exchange process is shown on Fig.4.

![Packet-ACK exchange](images/fig4.png)

A generic scheme of a Packet-ACK exchange

Such an exchange scheme causes a situation, when each ACK message contributes to an additional network load caused by service messages transmission and negatively affects an overall network performance for the data packets, especially in wireless transmission environment with high contention for radio resources. In order to minimize a negative effect from too many ACK transmissions, an “ACK delay timeout (DACK)” value has been introduced. This parameter reduces a number of ACKs to a single one for any number of packets, received within the DACK interval. So, if the packet data rate increases, the number of ACKs stays constant.

From the logic of the sender node, it sends the first packet towards the destination and waits for the ACK message. The waiting time is called “ACK delay timeout (TACK)” and is calculated as:

TACK = RTTe + DACK + eps									(2)

where:

RTTe – expected Round Trip Time between sender and receiver;

DACK – ACK delay timeout;

eps – time correction value, which considers random delays occurring on L2 layer due to various reasons, such as: CSMA/CA timeouts, L2 ARQ retransmissions due to sporadic interference/collisions, and so on;

If the sender node receives the ACK within the TACK interval, it gets a reward value from this ACK and updates a relevant estimation value for the corresponding neighbor.

Otherwise, if the sender does not receive the ACK within the TACK interval, it considers a packet transmission as the failed one, and updates the estimation value towards this neighbor with negative reward.

### Reward generation

A mechanism of reward generation plays an important role in overall packet forwarding procedure, since it basically defines a degree of “flexibility” in the packet forwarding decisions. For example, if the reward values do not greatly vary between “good” and “bad” routes, the nodes will simply not use more optimal path most of the time, instead, there is a high probability, that the packets will go in the most inefficient way, causing more packet losses and delays. In the same way, if a reward with very small negative value will be generated after failing to receive the ACK message, the corresponding entry will decrease the estimation value for this route too slow, so the succeeding packets will likely to be sent and lost along the same route with higher probability.

On the other side, if the reward values between “good” and “bad” actions will vary greatly, it will cause some “inflexibility” in route selection, since the route with very high value will be chosen most of the time, avoiding the other route possibilities, which could potentially be better in current situation. The same is with negative reward – if the negative reward will have large negative value, it will significantly affect and lower an estimation value of this route, which could be harmful in case of rare packet losses, occurring on the most optimal routes.

Therefore, an optimal balance should be found between low and high rewards, as well as for the negative feedback in case of packet or ACK losses.

In the current implementation of the RLRP, the reward value generation is done in the following way:

– when a node receives a packet from the sending node, it calculates its average estimation value towards the destination address of the received packet, as:

reward = Qavg = sum(QDST_IP) / Nvalues 								(3)

– the calculated average estimation value Qavg, then, is being assigned and sent back to the sender in the ACK message;

After receiving the ACK, the sender node, basically, gets a general information about “how good is this neighbor for such destination”, or “how good are the routes of this neighbor” towards the destination address. If the average estimation value is high, it means, that this neighbor is located closely to the destination, or it has many other good opportunities for forwarding the packet further. In contrast, if the average value is low, then either the neighbor is located farther from the destination, or it has too few forwarding opportunities for the given destination. In any case, the node, after receiving the ACK, updates its own route entry towards this neighbor with either high or low reward value.

In case if a packet or an ACK is lost, the node should assign some negative reward value and update its route entry accordingly. Since the estimation values range from 0 to 100, the negative reward value is set as a constant and equal to -1.
