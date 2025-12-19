# gRPC (google Remote Procedure Call)

RPC is a framework of communication in distributed systems. I t allows one program on machine to communicate with another program on remote machine without knowing its remote. The concept of RPC has been around since 1970s.

gRPC is a modern open source high performance RPC framework that can run in any environment. It was developed by google and is now maintained by the Cloud Native Computing Foundation (CNCF). gRPC uses HTTP/2 for transport, Protocol Buffers as the interface description language, and provides features such as authentication, load balancing, and more.

* It works by installing a gRPC library for your program. 
* Defining a protobuf file that describe the data structure.
  * Protobuf files hare .proto extension
* Writing code that works with gRPC.

Distributed systems like Kubernetes uses gRPC for pod communication.