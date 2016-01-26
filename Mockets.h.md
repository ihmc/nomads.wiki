# Mockets.h
1. [Mockets(3)](#mocket3)
1. setIdentifier(1)
1. getIdentifier (0)	
1. registerPeerUnreachableWarningCallback (2)
1. registerSuspendReceivedWarningCallback (2)
1. registerPeerReachableCallback (2)
1. getStatistics (0)
1. bind (2)
1. connect(2)
1. connect(3)
1. connect (4)
1. reEstablishConn (1)
1. resumeAndRestoreState (2)
1. connectAsync (2)
1. finishConnect (0)
1. getRemoteAddress (0)
1. getRemotePort (0)
1. getLocalAddress (0)
1. getLocalPort (0)
1. isConnected (0)
1. close (0)
1. suspend (2)
1. getState (1)
1. enableCrossSequencing (1)
1. isCrossSequencingEnabled (0)
1. getSender (2)
1. getOutgoingBufferSize (0)
1. send (8)
1. gsend (8+)
1. gsend (10)
1. getNextMessageSize (1)
1. getCumulativeSizeOfAvailableMessages (0)
1. receive (3)
1. receive (2)
1. sreceive (3+)
1. replace (9)
1. cancel (3)
1. setConnectionLingerTime (1)
1. getConnectionLingerTime (0)
1. getMTU (0)
1. getMaximumMTU (0)
1. activateBandwidthEstimation (1)
1. activateCongestionControl (0)
1. debugStateCapture (0)
1. useTwoWayHandshake (0)
1. setTransmitRateLimit (1)

### API METHODS FOR EASY CONFIGURATION OF SATELLITE LINKS

1. setKeepAliveTimeout (1)
1. disableKeepAlive (0)
1. setInitialAssumedRTT (1)
1. setMaximumRTO (1)
1. setMinimumRTO (1)
1. setRTOFactor (1)
1. setRTOConstant (1)	
1. disableRetransmitCountFactorInRTO (0)
1. setMaximumWindowSize (1)
1. setSAckTransmitTimeout (1)
1. setConnectTimeout (1)
1. setUDPReceiveConnectionTimeout (1)	
1. setUDPReceiveTimeout (1)

### API METHODS FOR GENERAL UTILITIES

1. readConfigFile (1)
1. resetTransmissionCounters (0)
1. enableTransmitLogging (1)


# API Interface Presentation

### Mocket(3)
***
**Return type**: Void

**Parameters**: 
* const char *pszConfigFile = NULL Path to the configuration file.
* CommInterface *pCI = NULL	
* bool bDeleteCIWhenDone = false	

Description:
