This page will describe necessary steps in order to setup the gateway operational mode on the routing node. 


***


# Basic description

Since version `0.2.0`, the RLRP protocol supports a so-called "Gateway Mode" of operation, which means that now it is possible to forward the packets with a foreign (outside of the given address space) destination address towards the RLRP-gateways. The general concept is illustrated below.

![Gateway](images/gateway_concept.png)

Essentially, the RLRP nodes, working in the Gateway Mode, are being assigned with additional "virtual" address `0.0.0.0`, which tells the other (local) nodes to forward the packets with external destination towards them. Accordingly, in order to find this route, the intermediate (local) nodes initiate the similar Path Discovery procedure with RREQ/RREP broadcasts towards the nodes with `0.0.0.0` address. This procedure is absolutely the same as in the case with the local addresses.

The key point here is the way how the intermediate (local) nodes determine that the packet indeed has the external destination address. In RLRP, there are three modes which realize different logic for this - `local`, `public` and `disabled`. The corresponding option is called `GW_TYPE` and located in the `conf.py` file. The default value is `local`.

* `local` mode:
   
   In this mode, before processing the incoming packet, the nodes check the destination address, and determine whether it has private or public format (see [RFC 3927](https://tools.ietf.org/html/rfc3927) and [RFC 6890](https://tools.ietf.org/html/rfc6890)).

   For example, if the destination IP is `10.0.0.111`, or `192.168.31.5`, or `172.16.0.5`, or `fd12:3456:789a:1::1`, or `fe80::fffe:4cff:5ea5:1` - they all will be marked as "local" ones - and the RLRP will try to find the nodes with such IPs **inside** the mesh network.

   However, if the packet has public destination IP (e.g., ``8.8.8.8``), the RLRP will then detect it and will forward this packet towards a gateway node.

* `public` mode:

   In this mode, the nodes determine if the packet has external destination address by using the information from the Path Discovery procedure. If the Path Discovery procedure fails to find a route for the given destination address, then the node assumes that this destination is located outside the local mesh network and, hence, forwards it to the nearest gateway.

   If a node works in `public` mode, then it can be assigned with any type of IP address, without any division on private or public subnets. This means, that the mesh network initially assumes that ANY formats of IP addresses can be used inside the RLRP mesh network, however, if a node fails to find a route towards the RLRP node with the given IP, then such packets are forwarded to the gateway nodes.

* `disabled` mode:

   If disabled mode is activated, then nodes in the RLRP mesh network make no assumption about gateway nodes, and will always try to find a route towards any destination IP only within the mesh network.

   This mode, basically, tells the network that ALL possible IP addresses can only be located inside the given network.

# Gateway Mode setup
