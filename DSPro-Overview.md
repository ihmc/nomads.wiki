The Proactive Dissemination Service (DSPro) extends the capabilities of [DisService](https://github.com/ihmc/nomads/wiki/DisService-Overview) by efficiently and proactively disseminating information to the edge nodes by means of replication and forwarding policies. The proactive behavior is the result of the integration of policies and a distributed learning algorithm that takes into account the history of previously requested information, along with the characteristics of the target nodes and the mission. As new information becomes available, DSPro matches it against the mission profile and pushes relevant information to the edge nodes. Information that is selected to be pushed is sorted based on the predicted time to use as well as the confidence value of the prediction.


DSPro has been developed and tested on Microsoft Windows, Linux and MacOSX, and it is likely to work on other flavors of Unix. DSPro has also been ported on Android. Support is currently provided for Android 2.2 and newer versions.


DSPro is written in C++, it operates at the application layer, and therefore it does not rely on any particular driver/libraries. DSPro also offers a Java API that is available through proxies that communicate to DSPro via TCP Sockets. By default DisService proxy clients and server communicate on port 56487. A different port can be specified in the [DisService configuration](https://github.com/ihmc/nomads/wiki/DisService-Configuration) file.

# Project Structure
The following list describes the main directories and content of the DSPro Project.
* `aci/cpp/dspro2` - Source files of the DSPro Project
* `aci/cpp/dspro2/linux` - Linux Makefiles to compile DSPro under a 32/64 bit Linux OS.
* `aci/cpp/dspro2/win32` - Microsoft Visual Studio 2013 Solution and Project files
* `aci/conf` - Folder containing all configuration files of DSPro

# Compilation
To compile DSPro under Windows operating systems it is possible to open the DSPro solution file using Microsoft Visual Studio and compile the application from there.

To compile DSPro under Linux operating systems, the gcc compiler and the make and configure commands need to be installed on your system. The folder `aci/cpp/dspro2/linux` contains the necessary Makefile. The Makefile detects the local computer architecture and compiles the code accordingly.

In order to launch compilation, open a terminal and change your current directory to `your/path/to/aci/cpp/dspro2/linux`. From there, simply type and execute `make`.

# Running DSPro

# Configuration
The `aci/conf` directory contains the configuration file for DSPro, in addition to those of other components of the Agile Computing Middleware. At startup, DSPro will read the configuration file given as an argument to the executable. An example of such file can be found in `aci/conf/dspro.properties`. Further information on DSPro configuration parameters can be found at the [corresponding entry of this wiki](https://github.com/ihmc/nomads/wiki/DSPro-Configuration).