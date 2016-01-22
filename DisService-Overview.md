DisService implements a [publish-subscribe](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) system that offers a [delay-tolerant](https://en.wikipedia.org/wiki/Delay-tolerant_networking) Dissemination Service for [mobile ad-hoc networks](https://en.wikipedia.org/wiki/Mobile_ad_hoc_network). Data is published within a group, and delivered only to those client that subscribe that group.

DisService is written in C++. Its API can be use directly, or via proxies clients that connect to the DisServiceProxyServer via TCP connection.

By default DisService proxy clients and server communicate on port 56487. A different port can be specified in the [DisService configuration](https://github.com/ihmc/nomads/wiki/DisService-Configuration) file.