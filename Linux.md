# Linux

## Linux Namespaces

Each systems initially has one single namespace, where all system resources are
shared. Additional namespaces can be created on demand.

There are multiple kinds on namespaces; a given process belong to one namespace
of each kind (each isolating a certain group of resources):
+ Mount (mnt)
+ Process ID (pid)
+ Network (net) - each network interface belongs to exactly one namespace (but
  can be moved from one to another)
+ Inter-process communication (ipc)
+ UTS - hostname and domain name
+ User ID (user)

## Linux Control Groups

Cgroups limit the resource usage of a process (or group of processes).
