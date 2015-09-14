# Provisioning a cluster with DPDK vRouter howto
This document describes steps necessary for provisioning an OpenStack cluster using the OpenContrail networking solution with an userspace DPDK vRouter implementation.
 
## Prerequisites
1. One or more x86 servers running Ubuntu 12.04 or Ubuntu 14.04.2
1. A contrail-install-packages*.deb package for Ubuntu 12.04/Ubuntu 14.04 with OpenStack Icehouse release included.

## Preparation of a testbed.py
A `testbed.py` file describes a configuration of a cluster that is to be provisioned. It has a *Python* format and specifies all the options necessary for creation of the cluster.

There is only one entry in the testbed.py file that has to be included for the DPDK vRouter mode in addition to the regular ones. Each node that is supposed to use the DPDK vRouter instead of the kernel module has to be listed in the env.dpdk dictionary, ie:

    env.dpdk = {
        host1: { 'huge_pages' : '50', 'coremask' : '0xf'},
        host2: { 'huge_pages' : '50', 'coremask' : '0xf'},
    }

Where:
* `huge_pages` - Specify what percentage of a host memory should be reserved for the huge pages. This memory is then used by the vRouter and the QEMU for allocating memory resources for the VMs spawned on that host.
* `coremask`   - Specify a CPU affinity mask to run vRouter with. The vRouter will use only the CPUs specified here for its threads of execution. Supported formats are: hexadecimal (like 0xf), comma-sepparated list of CPUs (like 1,2,4), dash-separated range of CPUs (like 1-4).

Both `huge_pages` and `coremask` entries are obligatory. Not every node has to be listed in the `env.dpdk` dictionary. The ones that are not will use the kernel vRouter module. This allows for a so called mixed setup, where different nodes use different versions of the vRouter.

## Using fab tool to provision a cluster
Provisioning of a DPDK vRouter mode cluster does not differ from a regular one that uses the kernel vRouter module. In order to accomplish that follow the steps:

1. Copy the `contrail-install-packages*.deb` file into the host that has been configured as a `host_build` in your `testbed.py` file.

1. Log-in into the `host_build` node and install the package (assuming it is in your $HOME directory):

        # dpkg -i ~/contrail-install-packages_3.0-*~icehouse_all.deb

1. Run the `setup.sh` script from `/opt/contrail/contrail_packages`:

        # cd /opt/contrail/contrail_packages/
        # ./setup.sh

1. Copy your `testbed.py` file into `/opt/contrail/utils/fabfile/testbeds/` directory.

1. From the `/opt/contrail/utils` directory issue the following fab commands:

        # cd /opt/contrail/utils
        # fab install_pkg_all:~/contrail-install-packages_3.0-*~icehouse_all.deb
        # fab upgrade_kernel_all
        # fab install_contrail
        # fab setup_interface
        # fab setup_all

After these steps your cluster with nodes using the DPDK vRouter implementation is ready to use.

