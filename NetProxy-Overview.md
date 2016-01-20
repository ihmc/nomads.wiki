# Introduction
NetProxy is a transparent network proxy for legacy/COTS applications. In particular, it has been used to remap the TCP protocol used by applications to other protocols such as Mockets that provide better performance over a range of wireless and other degraded networks. Therefore, NetProxy is the component of the Agile Computing Middleware (ACM) that provides transparent integration between legacy/COTS applications and the middleware.

NetProxy operates in two primary modes - Host mode and Gateway mode. In Host mode, NetProxy is installed an each node that runs legacy applications. In Gateway mode, it is installed on standalone nodes that sit between Local Area Network (LAN) segments and routers. Currently, Host mode and Gateway mode cannot be mixed in the same installation, but that capability will be available in the future.

When operating in Host mode (HM), NetProxy relies on the Tun/Tap driver to create a virtual network interface on the host. To use NetProxy, applications simply need to be reconfigured to use the IP address assigned to the virtual network interface. Host mode is supported on Win32 and UNIX/Linux systems.
The Figure below shows a node that hosts two applications and runs NetProxy in Host mode.


 ![Example of a node with NetProxy running in HM](https://github.com/ihmc/nomads/blob/master/docs/NetProxy%20Host%20Mode.jpg)


When operating in Gateway mode (GM), NetProxy runs on a separate node (which is typically running UNIX/Linux) that has two network interfaces (typically Ethernet). The internal interface connects to the local LAN segment and the external interface connects to a router.
The Figure below shows a WAN/MANET/SATCOM network that connects three LANs. The gateway node of each LAN runs NetProxy in Gateway mode. Legacy/COTS applications running in one of the LANs can communicate with applications in other LANs through the instances of NetProxy installed on gateway nodes.


![Example of a network that connect three LANs. The gateway of each LAN runs NetProxy in GM](https://github.com/ihmc/nomads/blob/master/docs/NetProxy%20Gateway%20Mode.jpg)


# Project Structure
The following list describes the main directories and content of the ACM NetProxy Project.
- aci/cpp/netProxy - Source files of the ACM NetProxy Project
- aci/cpp/netProxy/linux - Linux Makefiles to compile NetProxy under a 32/64 bit Linux OS.
- aci/cpp/netProxy/win32 - Microsoft Visual Studio 2013 Solution and Project files
- aci/conf - Folder containing all configuration files of NetProxy


# Configuration
The aci/conf directory contains all configuration files of NetProxy in addition to those of other components of the Agile Computing Middleware. At startup, NetProxy will read the following files: _netproxy.cfg_, _proxyAddrMapping.cfg_, _proxyEndPoints.cfg_, and _proxyUniqueIDs.cfg_. Each file has a specific purpose and may contain several configuration parameters.
This wiki will only go through the most important entries in each file, but brief explanations for each parameter can be found directly in the configuration files. The character '#' marks comments in NetProxy configuration files.

## netproxy.cfg
This file allows to set a variety of different configuration parameters for NetProxy. The most important ones follow.

**NetProxyUniqueID** is a 32bit positive integer (an ID) that univocally identifies the instance of NetProxy running on a specific machine. If no ID is specified, NetProxy will use the 32 bit IPv4 address of the external network interface.

**GatewayMode** allows to set the operational mode of NetProxy. True for Gateway mode, false for Host mode.
* If GM is selected, **InternalInterfaceName** and **ExternalInterfaceName** permit to choose the name of the internal and the external network interfaces, respectively.
* If HM is selected, only **ExternalInterfaceName** will be read to acquire the name of the external network interface connected to the network.

**EnabledConnectors** accepts a list of comma-separated strings that defines the protocols that the NetProxy will support to receive connection requests from remote NetProxy instances. Allowed values are _Mockets_, _TCP_, and _UDP_.

**MocketsListenPort**, **TCPListenPort**, and **UDPListenPort** specify the TCP and UDP port numbers on which the NetProxy will listen for incoming connection requests from remote NetProxy instancies. Specified port numbers will be used if the respective protocol is enabled in the **EnabledConnectors** entry.


## proxyUniqueIDs.cfg
This file contains information about remote NetProxy instancies and connections to them. Each line refers to a different instance.
The format of each line is defined in the configuration file. The most important fields are:
* **RemoteProxyIPAddr**, the network IP address of a remote machine that runs an instance of NetProxy;
* **NetProxyUniqueID**, the unique ID for that remote NetProxy (if no ID is specified, the 32bit integer number that corresponds to the network IP address written in the previous field is used). This ID needs to match the one specified on the _netproxy.cfg_ file on the remote machine;
* **MocketsPort**, **TCPPort**, and **UDPPort**, the port numbers on which the remote NetProxy listens for incoming connections;


## proxyAddrMapping.cfg
This file contains information about what machines/applications are reachable through each single remote NetProxy. Traffic addressed to those machines/applications will be processed by the local instance of NetProxy, in accordance with the settings defined in the _proxyEndPoints.cfg_ file.
If Host mode is used, only one virtual network IP address will be reachable. Conversely, if Gateway mode is used, multiple machines can be reached through a single NetProxy.
Each line in this file is in the format:
> RemoteHostIPAddressRange RemoteNetProxyUniqueID

**RemoteHostIPAddressRange** is in the format IP[:Port] and represents the (virtual) address of one or more hosts reachable through the NetProxy identified by _RemoteNetProxyUniqueID_. Ranges are supported using hyphens.
For instance, 192.168.1.1-5 identifies 5 different IP addresses that belong to the same subnetwork 192.168.1.X.

**RemoteNetProxyUniqueID** is the unique ID of the remote NetProxy through which the hosts specified by _RemoteHostIPAddressRange_ are reachable. This value needs to match the one specified in the proxyUniqueIDs.cfg file.


## proxyEndPoints.cfg
This file contains information about what traffic NetProxy needs to process.
Each line is in the format:
> SourceIP:SourcePort DestinationIP:DestinationPort ProcessingOptions

The format of pairs <**SourceIP:SourcePort** **DestinationIP:DestinationPort**> support ranges through hypens ('-') and any value that a field can assume by means of the star ('*') characher.

**ProcessingOptions** above stands for a set of options that users can enable to remap traffic and apply compression to traffic flows generated by applications. Typical configurations include remapping TCP traffic over a reliable sequenced Mockets connection and applying zlib compression to data in its segments. This can be done using the following two options: _TCP=MocketsRS_ and _TCPCompression=zlib_. In the file, different processing options are separated by semicolon (';') characters.