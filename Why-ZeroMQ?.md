![alt text](http://blog.serverdensity.com/wp-content/uploads/2010/05/0mq.png "0MQ")

ZeroMQ (also known as ØMQ, 0MQ, or zmq) looks like an embeddable networking library but acts like a concurrency framework. It gives you sockets that carry atomic messages across various transports like inter-process and TCP. 

Its asynchronous I/O model gives you scalable multicore applications, built as asynchronous message-processing tasks.

You can connect sockets N-to-N with patterns like fan-out, pub-sub, task distribution, request-reply and the new [ZMTP](https://rfc.zeromq.org/spec:37/ZMTP) 3.1 resource property.


Distributed Messaging thanks to the ZeroMQ Community.

-  Carries messages across inproc, IPC, TCP, multicast.

-  Smart patterns like pub-sub, push-pull, and request-reply.

-  Resource Property (NEW in [ZMTP](https://rfc.zeromq.org/spec:37/ZMTP) 3.1!)

-  High-speed asynchronous I/O engines, in a tiny library.

-  Backed by a large and active open source community.

Go [Read the guide](http://zguide.zeromq.org/page:all) and [Learn the Basics](http://zguide.zeromq.org/)