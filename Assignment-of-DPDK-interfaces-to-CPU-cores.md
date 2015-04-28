Vrouter supports the folowing interface types.

- Physical interface on which packets are sent/received on the wire
- vhost0 interface to send/receive packets to/from the host kernel
- pkt0 interface to send/receive packets to/from the vrouter agent process
- virtual interfaces to send/receive packets to/from virtual machines

In the testbed file, it is possible to specify which CPU cores the vrouter
process will run on. These CPU cores are responsible for forwarding packets
to/from the above interfaces. The physical interface usually has multiple
queues and is the first interface added. Each receive queue of the physical 
interface is assigned to one CPU core. If the number of receive queues is
higher than the number of forwarding cores, some receive queues will not be    
used. Similarly, each transmit queue of the physical interface is assigned
to one CPU core. If the number of CPU cores is higher than the number of       
transmit queues, vrouter creates DPDK rings between the unused CPU cores and
the first CPU core. These rings are used to transmit packets from the
unused CPU cores that are destined for the physical interface.

The other interface types have only one queue and vrouter assigns the
least used CPU core to the receive and transmit queue. If the number of CPU
cores is higher than the number of transmit queues for the interface, DPDK rings
are created between the the other CPU cores and the least used used CPU core for
transmitting packets that are destined for the interface from the other
CPU cores.

The CPU core which has the least number of receive queues and DPDK rings
assigned to it is considered the least used CPU core. Also, one CPU core is 
dedicated to handle packets for the pkt0 interface and this CPU core is not
assigned to a queue for the other interface types.
~                                                            