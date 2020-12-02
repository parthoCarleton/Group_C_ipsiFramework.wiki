# Introduction
## Scope and Intention 
This document state the software requirement that address the problem statement of abstracting the complex low-level system’s communication protocol of Linux based operating system .

We address the complex nature of using inter process communication protocol of Linux based operating system by developing a framework that abstracts the use of low-level system API’s that are exposed by the operating system. Thus, our framework will address the issue by stating interfacing API that will handles Operating systems’ communication protocols thereby abstracting the system and hardware dependent complexity in order to perform inter process interaction between applications.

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

## Intended Audience
This document is intended towards application developer aimed to use inter-process communication feature for two-way application interaction. Furthermore, the reader of the documents should be aware about the use of shared and static library in Linux environment and the behavior of their system while using our proposed framework

# Overall Description
IPSI framework is a library that allows multiple applications to connect and perform a service request. This framework abstracts the complex low-level system’s communication protocol by revealing a simplified service interface that can be used by the applications to invoke service requests to other applications.

The proposed framework can address the complex issue of the application that are bounded to use certain and specific communication protocol for their application interaction with other processes within the system. This issue can be resolve with the use of IPSI framework by abstracting OS’s inter-process communication protocol and allowing application to be independent of any OS’s specific inter-processing communication protocol

![](https://github.com/parthoCarleton/Group_C_ipsiFramework/blob/docManuals/doc/html/Capture.PNG)

Applications within OS domain will be able to communicate effectively without interacting with OS’s low-level APIs, also it is independent from using particular inter-process communication API that are exposed by the OS’s. Thus, making the application, operating systems independent.