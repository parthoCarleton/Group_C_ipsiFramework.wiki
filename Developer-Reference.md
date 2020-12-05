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
**Note: Use 1st option only if you are sure that all the dependence are present in your system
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
Select "0. Build ipsi Shared library"
```

***The library libipsi.so will be kept in ipsi/bin folder***


# Execute Unit Testing
To execute unitTesting and see the LCOV report please follow below steps 

# API interface and integration
# About Demo Application
# Functionality Overview
# Nonfunctional Consideration