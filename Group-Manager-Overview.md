GruMP protocol and the Group Manager

Inside the GroupManager configuration file grpMgr.properties, it is necessary to specify the network interfaces that the GroupManager, and for each interface the correspondent advertisement mode, to be chosen among the following ones

`# Syntax: IP_ADDR/ADVERTISEMNT_MODE`

`#`
`# Currently these advertisements modes are supported:`
`#`
`# - UDP_BROADCAST`
`# - UDP_MULTICAST`
`# - UDP_MULTICAST_NORELAY`
`# - XLAYER_BROADCAST`
`# - XLAYER_MULTICAST`
