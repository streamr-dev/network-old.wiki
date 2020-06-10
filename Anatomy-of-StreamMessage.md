# Anatomy of `StreamMessage`
Arguably the most important message type in the Streamr network is the `StreamMessage` type that carries the actual payloads published by users. All other control messages exist to facilitate the proper dissemination of `StreamMessage` to interested parties in a timely and accurate manner.

The technical description of what a `StreamMessage` looks like and how it is structured can be found in the [Protocol specification document](https://github.com/streamr-dev/streamr-specs/blob/master/PROTOCOL.md#streammessage) under the streamr-specs repository. That document contains necessary details, down to individual fields, their types and their valid values, to implement software which can communicate with the Streamr network natively.

However, for the purposes of this document, we need not visit minute details. Instead, this document describes `StreamMessage` and its fields at a higher, more conceptual level, providing context and motivation for the choices made.

## Structure

A `StreamMessage` consists of eight fields, seven of which are pertinent to this discussion. They are: 
`content`, `messageId`, `previousMessageReference`, `contentType`, `encryptionType`, `signatureType`, and `signature`.

### Content
This is rather self-explanatory. It is the original content published by the user. It may be encrypted or unencrypted.

### Message ID
Message ID is the most complicated of the fields but also perhaps one of the most important ones. A Message ID is a tuple and thus consists of fields itself. These fields are: `streamId`, `streamPartition`, `timestamp`, `sequenceNumber`, `publisherId`, and `msgChainId`. These fields together provide a _unique identifier_ for a message in the Streamr network. That is to say, at any given point in time, there cannot exist two different messages in the Streamr network with the same exact Message ID.

Certain fields of the Message ID facilitate the _ordering of messages_ to varying degrees of exactness. This is explained in further detail in the following sub-sections whenever relevant. 

### streamId
To avoid having every node receive every message in the Streamr network, messages are grouped into interest groups called _streams_. This is analogous to the concept of topics in publish-subscribe services. A message will indicate the stream it belongs to by including the streams unique identifier, the `streamId`, in its Message ID.

### streamPartition
In certain high-volume use cases, the rate of messages published into a single stream may become cost prohibitive for a single computer to handle. This is where partitioning comes into play. By default, a stream will consist of one partition. But in a high-volume use case, we can have multiple partitions that are numbered starting from zero. A message will indicate the partition number it belongs with field `streamPartition`. In the single partition scenario, this will always equal to zero.

It can be useful to think of partitions as sub-streams of sorts. Any message will get published to only of the partitions, and a subscriber needs to explicitly subscribe to each of the partitions separately. 

### timestamp
Timestamp provides the point in time when the corresponding payload was published to the Streamr network. Of the majority of time, it will be given as milliseconds since Unix Epoch. However, it is possible to use integers from any monotonically increasing integer sequence with the understanding that a message with a larger timestamp will be interpreted to have happened after any message with a lower timestamp.

Timestamps provide ordering for messages. This ordering will, however, be inexact even in the case of a single stream. This is because (a) differences in internal clocks in the presence of multiple publishers and (b) the ability for multiple messages to be published at the same exact timestamp.

### sequenceNumber
Sequence number is an integer that acts as a tiebreaker in the case in which a publisher publishes multiple messages at the same exact timestamp. The sequence number is publisher and message chain specific: you can only meaningfully break ties between messages published by the same publisher and belonging to the same message chain.

### publisherId
Given that multiple publishers can publish messages to the same stream, the field `publisherId` acts as an identifier for the publisher of a message. This will usually be the Ethereum address of the publisher. When a message is accompanied by a signature, it will be assumed that the message was signed using `publisherId`.

### msgChainId
The last field identifies a message chain within a (streamId, streamPartition, publisherId) triplet and should be uniquely chosen within the context of said triplet. In practice, it is often randomly generated when a publisher starts, and is thereafter set on all messages published. Only when the publisher is restarted does the field get re-generated. It is therefore analogous to something like a cookie or a session id.

The message chain ID, `msgChainId`, allows us to identify a subset of messages of a stream that were published by the same publisher during the same session. Those messages are said to belong to the same _message chain_. Messages within a message chain can be _exactly ordered_ which means that we can order them exactly as they were published.

## Previous MessageReference

In the previous section we described message chains. They are subsets of stream messages that can be ordered exactly as they were published. The requirement being that the messages in question have the same publisher and message chain ID.

The `previousMessageReference` field is a tuple consisting of a timestamp and a sequence number. Given that a message is part of a message chain, this field makes reference to the previous message in that chain. It is enough to provide the timestamp and sequence number to fully construct the Message ID of the previous message, as the rest of the fields take on the same values as the referencing message's Message ID.

The messages in a message chain form a structure akin to the linked list. Each message contains a pointer to the previous message. Starting from the last observed message, one can unravel the chain of messages in backwards manner.  

This linked list structure enables _gap detection_. This is the ability of a subscriber to detect if they are missing some of the messages in the message chain (e.g. due to network problems) and react accordingly. Conversely, this also enables a subscriber to verify that they have received all the messages of a chain. There is one additional requirement for these features, however, and that is that the subscriber be actively receiving at least some portion of the newest messages, and in the case of an inactive stream, the last message. 

