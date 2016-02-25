`aci/conf/dspro2.properties`: contains all the possible configuration parameters for DSPro and their description.
Depending on the transport adaptors that are enabled, it may be necessary to also configure [DisService](https://github.com/ihmc/nomads/wiki/DisService-Overview), [Mockets](https://github.com/ihmc/nomads/wiki/Mockets-Overview), or [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol):
- `aci/conf/disService.properties` contains all the possible [configuration parameters for DisService](https://github.com/ihmc/nomads/wiki/DisService-Configuration) and their description.
- `mockets/conf/mocketsdefault.conf` contains all the possible [configuration parameters for Mockets](https://github.com/ihmc/nomads/wiki/Mockets-Configuration) and their description.

## Further steps to configure DSPro
- configure extra metadata attributes (an example of this file can be found at `aci/conf/dspro.metadata.extraattributes.xml`)
- configure the values that each metadata attribute can assume (an example of this file can be found at `dspro.metadata.extravalues.xml`)
