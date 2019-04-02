## Storage node and resends

This document outlines the terminology and operation of storage nodes in
Streamr network as discussed in the meeting on the 1st of April 2019.


### Briefly

A _storage node_ behaves similar to a regular node with the following
exceptions.
- It stores messages received into a persistent data store (e.g. Cassandra).
- Clients and nodes can request stored messages from it using short-lived
websocket connections.
- It has a distinct peer-type that lets other peers know that is a storage
node.

A _resend request_ is sent by a client or node to another node to request
previously propagated messages of a stream. Often the request can be
fulfilled by a non-storage node with the help of a short-term message cache.
When this is not possible, the request is delegated to a storage node.


### In detail

#### Step 1: Tracker registration
Upon connecting to tracker, a storage node will indicate its peer-type to
tracker using websocket headers. Thus tracker will know that it is dealing
with a storage node.

#### Step 2: Stream assignment
Storage nodes will be assigned to sets of streams and accompanying
neighbor nodes by tracker.

Storage nodes and tracker will regularly share state/instructions similar to
non-storage nodes. The exception here for storage nodes is that tracker will
assign them to streams they haven't subscribed to themselves. This is in place
to ensure that messages of all streams get stored as new streams emerge and
old ones becomes stale.


#### Step 3: Storing data
Every message received by a storage node will be written into a persistent
data store. Cassandra will be used for this purpose for now.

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
