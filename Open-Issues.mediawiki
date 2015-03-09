=Open vRouter/DPDK Issues=
==Loss of first packet in flow==
===Steps to reproduce:===
# Start VM1 and VM2 on a different compute nodes.
# On VM1 run: ping -c 3 &lt;ip_of_VM2&gt;
===Expected behavior:===
# 3 packets received
===Actual behavior:===
# 2 packets received (sometimes just 1)
===Description:===
The issue was partially fixed with https://github.com/srajag/contrail-vrouter/commit/4f9d70a9ca476985965d9d82a0ef15437251a0e3

Yet sometimes the packets still get lost.

==VM Restart Failure==
===Steps to reproduce:===
# Spawn a VM
# Shut off the VM
# Start the VM again
===Expected behavior:===
# VM spawns, shuts down, and starts again
===Actual behavior:===
# VM spawns, shuts down but does not start again until vRouter/DPDK is restarted
===Description:===
In vr_uvh_cl_listen_handler() we close the handler after the qemu connection has been accepted. The comment says: "Don't need to listen on the socket any more."

Apparently we open the UVH socket on vif --add, but we get the vif --add message just at the VM spawn, so we need to listen the socket until the VM is terminated.

Wojtek is looking into that.


==Agent Startup Failure:==
===Steps to reproduce:===
# Restart a compute node.
===Expected behavior:===
# vRouter/DPDK and the Agent is up and running.
===Actual behavior:===
The vRouter is up and running, but the Agent can not connect to the vRouter with the message: "Error connecting to socket /var/run/vrouter/dpdk_pkt0: Connection refused"
===Description:===
The problem appeared after the latest Agent rebase (dpdk-for-review5). vRouter creates dpdk_pkt0 socket after the vif --add type AGENT, but the Agent sometimes does not issue the command (or vRouter does not get the command) and tries to connect to the socket.

Michal is looking into that.

==No Virtual Interface TX Counters Updated==
===Steps to reproduce:===
# Run ping -f on one of the VMs.
# Run vif --list on the compute node.
===Expected behavior:===
# Interface RX and TX counters are roughly the same.
===Actual behavior:===
# TX counter is significantly lower RX counter.


==Uvhost Socket Deletion==
===Steps to reproduce:===
# Spawn new VM.
# Terminate the VM.
===Expected behavior:===
# A new uvhost socket appears in /var/run/vrouter
# The socket disappears at VM termination.
===Actual behavior:===
# After the termination, the socket is still in /var/run/vrouter
===Description:===
Unlink the file on vif --del.


==Checksums==
===Steps to reproduce:===
There are no checksum-related bugs noted yet, but IMO the packet will be dropped by GW due to invalid/no checksum.
===Description:===
See dpdk_if_tx(), TODO: checksums

==Compute Node with just 4-core CPU==
===Steps to reproduce:===
Launch a VM on a 4-core compute node.
===Expected behavior:===
# VM spawns.
===Actual behavior:===
# VM does not spawn (need to be confirmed with all the fixes)
===Description:===
When there is no enough CPU cores, the NetLink and pkt0 threads is blended into 1 thread (see VR_DPDK_MIN_LCORES). The NetLink and pkt0 sockets set to non-bloking mode with vr_usocket_non_blocking()

There is might be an error in dpdk_lcore_service_loop() or usocket logic.

==Compute Node Crashes at 40 Instances Launch==
===Steps to reproduce:===
Launch 40 new instances.
===Expected behavior:===
# 40 new instances are spawned OK.
===Actual behavior:===
# Error: No valid host was found
# qemu soft lockup - CPU#5 stuck for 22s!
===Description:===
May be related to other issues.

==Other Issues==
# VM get no host name after compute node reboot (to be confirmed).
# Fix all the TODOs.
# Add logs
# Add comments
# Rename functions to make them uniform
# New file decomposition
# Implement usock wakeup() function?
