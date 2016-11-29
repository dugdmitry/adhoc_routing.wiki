
# Programming Implementation of RLRP

This section describes a programming implementation side of the RLRP routing scheme, including the service messages headers, their format and location in the IP stack, broadcast and unicast packet transmission operation, custom ARQ scheme for service and data packets, as well as a description of the main threads for receiving the data from the application and network interfaces.

## Network interfaces

The RLRP provides two network interfaces for communication with both local application (which generates UDP/TCP traffic into the ad hoc network) and physical network for communication with the neighboring ad hoc nodes.
The first interface is being initialized every time the RLRP daemon `adhocd` starts, and presents a standard Linux virtual `tun` network interface, named as `adhoc0` by default. After IPv4 or IPv6 address assignment is done, the host network applications can start the communication by sending the packets to the virtual `adhoc0` interface. See the simple `ping` example in the `README` file.
The seconds interface is used for actual frame transmission to the real network, therefore, this interface should be enabled and be available prior the RLRP daemon initialization. This could be any physical network interface available for the network communication with the neighboring nodes, such as `eth0`, `wlan0`, `bt0`, etc.

In the most abstract way, the RLRP receives the packets from the application via virtual `adhoc0` interface, process them according to its destination address, inserts the RLRP header inside the packet, and sends it further to the physical network interface (i.e., `wlan0`). On the other end of the network, the destination node eventually receives the frame with RLRP header, process it, and sends it up to the application. The RLRP header is being inserted in all the packets coming from the virtual interface, and, exclude the header when the packets go back to the application, respectively. The RLRP header is located between L2 and L3 layers of the actual packet, as it is illustrated on the Figure 3. The actual size of RLRP header varies from the type of message being currently processed, i.e. unicast/broadcast data packets, or service messages. More detailed description RLRP header for each type of packets is presented in section “List of RLRP headers”.

![RLRP header](images/fig5.png)

