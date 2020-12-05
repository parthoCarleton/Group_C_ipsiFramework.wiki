# Introduction

This document is intended towards application developer aimed to use inter-process communication feature for two-way application interaction. Furthermore, the reader of the documents should be aware about the use of shared and static library in Linux environment and the behavior of their system while using our proposed framework. 

# Operating Environment
IPSI library currently abstract Linux OS’s IPC calls, that include low-level OS APIs with IPC services such as D-bus. Thus, the framework needs hardware that can run Linux with kernel version 3.2.x-x + and a D-Bus Message Bus Daemon with 1.x running on top of aforementioned Linux kernel version in order to perform its said duties

# Assumptions and Dependencies
IPSI library depends upon:
 * The IPC services such as D-bus daemon that is running on Linux.
 * Linux Security Architecture
 * Hardware capable of running Linux kernel 3.x.x +

# Build Shared Library- libipsi.so
To build libipsi.so you have 2 option: \
**Note: Use 1st option only if you are sure that all the dependence are present in your system, while
2nd option will prompt you to install the dependence in your system before building** ***libipsi.so***

> [Option 1st] Makefile:
``` 
cd Group_C_ipsiFramework 
cd ipsi
make
```
>[Option 2nd] Script:
``` 
cd Group_C_ipsiFramework 
sh runIPSI.sh
Select "0. Build IPSI Shared library -libipsi.so"
```

***The library libipsi.so will be kept in ipsi/bin folder***


# Execute Unit Testing

If you are executing the features of the project for the first time, it is unlikely that you will have all the dependent packages to run the project features. Hence, it is advisable to execute option 3 in script menu or Press 'Y' and install the dependent packages. If you have already gone through these step then you can skip this step by pressing any key letter (apart for 'Y/y') and the script will execute the unit-test and produce result in console and will open Firefox browser to show Line coverage report.

To execute unit-Testing and see the LCOV report please follow below steps:
``` 
cd Group_C_ipsiFramework 
sh runIPSI.sh
Select "2. Run Unit Test on IPSI framework"
```


# API interface and integration
As our product is a shared library (dynamic library) the integration of our library with application needs to be specified during the application's compilation time. \
\
Developer should follow below steps to integrate libipsi.so with intended application: 

* Follow the steps above to build libipsi.so
* IPSI library location : Currently found in ipsi/bin
* IPSI header file, that contains IPSI API function declaration : Currently found in ipsi/inc
* Place **ipsi.h** file in appropriate location where Application can use **libipsi.so** feature.
* Should use **-lipsi.so** flag to compile the application along with **libipsi.so**
 
> Note: \
For developers , we have written Demo application that will give you an overview of using **libipsi.so** feature. This include the compilations technique and the usability of **libipsi.so**. Furthermore , we advice you to go though **demo** folder and understand how the application can integrate and use **libipsi.so's** features.

# About Demo Application
To better explain the usability of libipis.so we have developed Demo Application to showcase scenarios where the applications can benefit from using libipsi.so.\
***Note: To run the Demo application we recommend you to execute it on freshly installed 20.04 LTS Ubuntu System.*** \

To execute Demo Application follow below steps:
``` 
cd Group_C_ipsiFramework 
sh runIPSI.sh
Select "1. Demonstrate the capabilities of IPSI framework"
```
***Note: If you are executing the features of the project for the first time, it is unlikely that you will have all the dependent packages to run the project features. Hence, it is advisable to execute option 3 in script menu or Press 'Y' and install the dependent packages.***

**Demo Applications**:\
**Video Control Application (Controller)** : \
Application act as Service Requester (SR) that has the ability to control as the ability to Control the rendering of Video graphics that are rendered by other specialize application capable to render Graphics on Console.

**Video Render Application (Service1 , Service2)**:\
Application act as Service Provider (SP) that has the ability to render Video graphics that are controlled by Service Requester Application.

**Scenarios**: \
Video Controller application wants to control multiple video-Graphics Console at same time.


![](https://github.com/parthoCarleton/Group_C_ipsiFramework/blob/fixDocument/doc/html/demopic.png)

# IPSI API Specification list

*int ipsiConnectionType(char *appName, char *connectionType)***
> This is an External API used by the application to register with IPSI library and specify its  role as "Caller"/"Server" along with a unique name.

*int ipsiMethodCall(char *appName,char* methodName)*
>This is an External API That will allow Service Requester to place service request.

*int ipsiListen()*
>This is an External API that will allow Service Provider to listen for service request. 

*int ipsiRegisterFunction(void (*funPtr)(), char *methodName)***
>This is an External API used to register callback functions for the services offered by the Service Provider.

*void ipsi_close()***
> This is an External API that will allow Service Provider application to stop listening to service request.

***Note: For more detail information you can refer ipsi.h Header file in ipsi/inc or refer Doxygen manual in doc/ folder***