ZeroMQ (also known as ØMQ, 0MQ, or zmq) looks like an embeddable networking library but acts like a concurrency framework. It gives you sockets that carry atomic messages across various transports like inter-process and TCP.

You can connect sockets N-to-N with patterns like fan-out, pub-sub, task distribution, request-reply, server-client and the new starting on ZMTP 3.1 resource property.

It's fast enough to be the fabric for clustered products. Its asynchronous I/O model gives you scalable multicore applications, built as asynchronous message-processing tasks.

Distributed Messaging thanks to the ZeroMQ Community.

-  Carries messages across inproc, IPC, TCP, multicast.

-  Smart patterns like pub-sub, push-pull, and request-reply.

-  Resource Property (NEW in ZMTP 3.1!)

-  High-speed asynchronous I/O engines, in a tiny library.

-  Backed by a large and active open source community.

Go [Read the guide](http://zguide.zeromq.org/page:all) and [Learn the Basics](http://zguide.zeromq.org/)