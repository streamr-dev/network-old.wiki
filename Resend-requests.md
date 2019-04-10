# Resend requests and L1, L2, L3 fullfillment
A _resend request_ is sent by a client to a node to request previously propagated messages of a stream. Different resend request types allow different conditions to be expressed. The three resend requests currently in use are
* _ResendLast_: request the last _n_ messages of a stream
* _ResendFrom_: request messages of a stream starting from a specific point in time
* _ResendRange_ request messages of a stream falling in between two points in time

To fulfill a resend request, a node will first try to find the messages from its own local data sources (L1). If this fails, it will contact neighbor nodes and ask them to fulfill the resend request, acting as a sort of proxy in the middle (L2). As a last resort, if the previous steps failed, it will ask a [storage node](Storage-nodes) to fulfill this request, again acting itself as proxy in between (L3).

If a node is unable to fulfill a resend request or if no messages are found, it will respond with control message `NO_RESEND`. However, if messages are found (directly or indirectly), the client is notified with control message `RESENDING`. This will be followed by multiple point-point `UNICAST` messages (one per found message). When the resend request has been fulfilled and there are no more messages to forward, the node will end the session by sending the client control message `RESENT`.

## L1 fulfillment

## L2 fulfillment

## L3 fulfillment

