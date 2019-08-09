- The _Streamr network_ is a distributed, peer-to-peer publish-subscribe system.
- A _peer_ is any participant in the Streamr peer-to-peer network.
- A _tracker_ is a peer that helps nodes discover other nodes. It keeps track of the global network topology, based on
which it sends instructions to nodes.
- A _node_ is a peer that propagates data in the Streamr network.
- A _broker_ (or broker node) is a node that also includes client-facing functionality via adapters and provides message persistence via storage solutions.
- A _client_ is an end-user (software) that connects to a broker to use the Streamr network .
- A _stream_ is a collection of messages uniquely identified by an id (and a partition).
- A _publisher_ is a client that connects to a broker and publishes messages to stream(s).
- A _subscriber_ is a client that connects to a broker and subscribes to the messages of stream(s).
