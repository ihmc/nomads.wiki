GruMP protocol and the Group Manager

## Network Interfaces
Configurable through the GroupManager configuration file `grpMgr.properties` (under `aci/conf`). The GroupManager requires to specify all the network interfaces that the component will use for the service discovery and transport of data. In order to do this, it is necessary to edit the property `aci.groupmanager.netIFs`. Each space-separated network interface can be specified by simply listing its current IP address. For each interface that is listed, it is required to add a / character, followed by the advertisement mode, to be chosen among the following ones:

`# Syntax: IP_ADDR/ADVERTISEMENT_MODE`

`# Currently these advertisement modes are supported:`

`UDP_BROADCAST`
`UDP_MULTICAST`
`UDP_MULTICAST_NORELAY`
`XLAYER_BROADCAST`
`XLAYER_MULTICAST`

Example: 

`aci.groupmanager.netIFs=10.2.8.15/UDP_MULTICAST_NORELAY 192.168.250.2/UDP_MULTICAST`

Configures two interfaces, one (10.2.8.15) in UDP_MULTICAST_NORELAY advertisement mode and the other one (192.168.250.2) in UDP_MULTICAST advertisement mode.