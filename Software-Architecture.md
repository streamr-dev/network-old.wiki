## Layered

The software consist of three layers, which are listed below from the lowest to the highest.

![Diagram of layers of architecture](diagrams/layers-of-architecture.svg)

- _Connection layer_ deals with network-level concerns such as forming connections and sending text/binary messages
over sockets or as datagrams. It wraps around a network library (currently [ws](https://www.npmjs.com/package/ws)) and
provides a library-independent interface for the higher levels.
- _Protocol layer_ is responsible for encoding messages before they are given to the connection layer to be sent out to
the network. It also decodes messages received from the connection layer and re-interprets them in terms of higher-level
concerns.
- _Logic layer_ is concerned with application-level concerns such as message propagation, stream management, duplicate and gap detection, resend requests, and in the case of the tracker, forming overlay topologies. The logic layer reacts to high-level events emitted from the protocol
layer and pushes new data to the Streamr network via the same layer. 

Layered architecture allows changing certain implementation details without having to make sweeping re-writes across
the entirety of the code base. For example, if we wanted to switch up our network to work on UDP instead of
WebSockets most of the code changes would be contained to the connection layer.

Another benefit of layered architecture is the ability to separate and address concerns at their approriate levels.
E.g., while IP addresses and ports may be crucial on the connection layer for establishing connections, a more abstract
notion of identity (say an Ethereum address) is appropriate on the logic layer.
