This document outlines the terminology and operation of storage nodes.


### Briefly

A _storage node_ behaves similar to a regular node with the following
exceptions.
- It stores messages received into a persistent data store (e.g. Cassandra).
- Clients and nodes can request stored messages from it using short-lived
WebSocket connections.
- It has a distinct peer-type that lets other peers know that is a storage
node.

Clients and nodes use [resend requests](Resend-requests) to request messages from a storage node, usually as the last resort if their internal caches cannot fulfill the requests.


### Operation in detail

The life of a storage node consists of connecting and registering to a tracker, receiving stream assignments, persisting incoming messages, and responding to request messages. 

#### Step 1: Tracker registration
Upon connecting to a tracker, a storage node will indicate its peer-type to the tracker using WebSocket headers. Thus tracker will know that it is dealing with a storage node.

#### Step 2: Stream assignment
Storage nodes will automatically be assigned to sets of streams and accompanying neighbor nodes by instructions sent by the tracker.

Storage nodes and trackers will regularly share state/instructions similar to non-storage nodes. The exception here for storage nodes is that trackers will assign them to streams they haven't subscribed to themselves. This is in place to ensure that messages of all streams get stored as new streams emerge and old ones becomes stale.


#### Step 3: Storing data
Every message received by a storage node will be written into a persistent data store. Cassandra will be used for this purpose for now.

Each stream has a pre-defined policy of how long its messages should be persisted. It is expected that the storage nodes would follow these policies.

#### Step 4: Fetching data
A client will send a resend request to a node it is connected to. The resend
request is a request for previously propagated messages of a stream bounded
either by a timestamp range or by the form "last _N_ messages" where _N_ is
a positive integer.

The node will attempt to fulfill this request using its local short-term
message cache. If it is unable to do so, e.g. cache doesn't cover request or
hasn't accumulated enough messages, it will ask one or more neighboring nodes
to do the same. If they are unable to as well, it will locate and ask a
storage node.

To locate the storage node, the node will ask the tracker, which will in turn
respond with the websocket address of an appropriate storage node. The node
will then proceed to open a websocket connection to that storage node and
forward the resend request to it. The response messages will be streamed from
the storage node to the (non-storage) node and from there back to the client,
thereby having the (non-storage) node act as a sort of a proxy in-between. As
soon as the response is done, i.e. all messages have been streamed, the socket
can be closed (presumably by the storage node).
