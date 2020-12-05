# Introduction
## Scope and Intention 

We address the complex nature of using inter process communication protocol of Linux based operating system by developing a framework that abstracts the use of low-level system API’s that are exposed by the operating system. Thus, our framework will address the issue by stating interfacing API that will handle the Operating systems’ communication protocols thereby abstracting the system and hardware dependent complexity in order to perform inter process interaction between applications.

## Acronyms and Abbreviations
| Acronyms |         Meaning             |
|----------|-----------------------------|
|API	|Application Programming Interface|
|IPSI	|Inter-Process Service Interface |
|IPC	|Inter-Process Communication|
|IDC	|Inter-Domain Communication|
|APP	|Application|
|OS	|Operating System|
|SR	|Service Request|
|SP	|Service Provider|
|RPC	|Remote Procedure Call|
|LOs	|Operating System with Linux Kernel Support|

# Product Description
IPSI framework is a library that allows multiple applications to connect and perform service requests. This framework abstracts the complex low-level system’s communication protocol by revealing a simplified service interface that can be used by the applications to invoke service requests to other applications.

The proposed framework can address the complex issue of the application that are bounded to use certain and specific communication protocol for their application interaction with other processes within the system. This issue can be resolve with the use of IPSI framework by abstracting OS’s inter-process communication protocol and allowing application to be independent of any OS’s specific inter-processing communication protocol

![](https://github.com/parthoCarleton/Group_C_ipsiFramework/blob/docManuals/doc/html/Capture.PNG)

Applications within OS domain will be able to communicate effectively without interacting with OS’s low-level APIs, also it is independent from using particular inter-process communication API that are exposed by the OS’s. Thus, making the application, operating systems independent.

# Functionality Overview
IPSI library is capable to perform remote procedure call within the Operating system domain on which it is running on. Furthermore, the library bridges the inter-process interaction between multiple application by translating service request from the application to low-level OS’s specific IPC calls in order to achieve inter-process communication across multiple application. Below we mentioned the functional features that are provided by the IPSI library.\
**Remote Procedure Call (RPC):** \
IPSI library is capable of RPC calls requested by the SR application in order to request for the services provided by the SP application. The implementation involves invoking the services / functionality that are registered by the SP applications with the IPSI library. \
**Stimulus/Response Sequences:**\
With SR application requesting for service request must register itself with IPSI library. SP applications needs to register its unique set of services with IPSI library that can be used by the SR application. Each service request made by the SR application to the SP application are asynchronous in nature.
\
**Functional Requirements**:\
For IPIS library to provide RPC functionality within its OSs domain it is highly depended on the functionality and the features that OS provide to perform IPC across its domain. Below we list the functional requirements for IPSI library to work effectively.

* D-bus: \
D-bus is a software bus, inter-process communication (IPC), and remote procedure call (RPC) mechanism that allows communication between multiple processes running concurrently on the same machine. Overmentioned software bus is commonly used in OS powered by Linux kernel for its application to perform IPC. IPSI library currently relies on D-bus that should be the part of the OS on which IPSI library will be used.

* Support for external dynamic libraries: \
IPSI library is shipped as shared library that will be supported for Linux kernel. Hence the OS with Linux kernel should allow use of external dynamic libraries.

*  Hardware Support:\
IPSI library is highly depended on LOs capability of supporting its application and its process on the hardware in which LOs is installed.

*  Dynamic binding: \
SR and SP application will be able to use IPSI library by doing dynamic binding during application’s compilation process. Thus, the application and IPSI library are loosely coupled in this process of dynamic binding. 

# Nonfunctional Requirements

**Performance Requirements:**\
IPSI library uses D-bus, as its core IPC mechanism, that is being operated on LOs. IPSI library uses session bus and it is depending on the performance of the session bus of the D-Bus application. Developer should be aware of the current version and the performance metrics of D-bus that is running on LOs.

**Safety Requirements** \
Although, IPSI framework library is robust application and is capable to handle un-desired input by the application. It might show undesired behavior if D-bus, that is being used by the LOs, perform unexpected behavior.

**Security Requirements** \
IPSI library security relies on LOs’s Security infrastructure on which IPSI library will provide its functionality. Thus, any compromises on the LOs’s Security infrastructure will make IPSI framework vulnerable to potential hacks.

**Asynchronous invocation of Service request**\
The nature of Service request raised by the application will be asynchronous hence any delay in the execution of the service request depends upon the capability of dbus used on the LOs. Furthermore, the response for the completion of the service request is not supported hence the application that as performed service request will not get any acknowledgement for the successful completion of its service request.

**Service Request with Arguments support**\
IPSI library do not support any functional arguments that can be passed along with service request. The request for such will be taken care for future development of IPSI library.
