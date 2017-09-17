You must have noticed that you can bind a port to any of the ZeroMQ Socket types. In theory, most stable part of the network (server) will BIND on a specific port and have the more dynamic parts (client) CONNECT to that.

ZMQ provides certain basic proxy processes to build a more complex topology with basic device patterns this implementation focus on Forwarder and Streamer.

### Forwarder
Forwarder device is like the pub-sub proxy server. It allows both publishers and subscribers to be moving parts and it self becomes the stable hub for interconnecting them.

![alt text](http://learning-0mq-with-pyzmq.readthedocs.io/en/latest/_images/forwarder.png "Forwarder")

This device collects messages from a set of publishers and forwards these to a set of subscribers.

### Streamer
Streamer is a device for parallelized pipeline messaging. Acts as a broker that collects tasks from task feeders and supplies them to task workers.

![alt text](http://learning-0mq-with-pyzmq.readthedocs.io/en/latest/_images/streamer.png "Streamer")

