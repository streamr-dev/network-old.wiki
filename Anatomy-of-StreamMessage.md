# Anatomy of `StreamMessage`
Arguably the most important message type in the Streamr network is the `StreamMessage` type that carries the actual payloads published by users. All other control messages exist to facilitate the proper dissemination of `StreamMessage` to interested parties in a timely and accurate manner.

The technical description of what a `StreamMessage` looks like and how it is structured can be found in the [Protocol specification document](https://github.com/streamr-dev/streamr-specs/blob/master/PROTOCOL.md#streammessage) found under the streamr-specs repository. That document contains necessary details, down to individual fields and their types and their valid values, to implement software which can communicate with the Streamr network nodes natively.

However, for the purposes of this document, we need not to go to the level of minute details. Instead, this document aims to describe the fields of `StreamMessage` and motivate the need for them at a higher, more conceptual level.

## Structure

A `StreamMessage` consists of eight fields, seven of which are pertinent to this discussion. They are: 
`content`, `messageId`, `previousMessageReference`, `contentType`, `encryptionType`, `signatureType`, and `signature`.

### Content
This is rather self-explanatory. It is the original content published by the user. It may be encrypted or unencrypted.

### Message ID
Message ID is the most complicated of the fields but also perhaps one of the most important ones. A Message ID is a record and thus consists of fields itself. These fields are: `streamId`, `streamPartition`, `timestamp`, `sequenceNumber`, `publisherId`, and `msgChainId`. These fields together provide a _unique identifier_ for a message in the Streamr network. That is to say, at any given point in time, there cannot exist two separate messages in the Streamr network with the same exact Message ID.  

### streamId
To avoid having every node receive every message in the Streamr network, messages are grouped into interest groups called _streams_. This is analogous to the concept of topics in publish-subscribe services. A message will indicate the stream it belongs to by including the streams unique identifier, the `streamId`, in its Message ID.

### streamPartition
In certain high-volume use cases, the rate of messages published into a single stream may become cost prohibitive for a single computer to handle. This is where partitioning comes into play. By default, a stream will consist of one partition. But in a high-volume use case, we can have multiple partitions that are numbered starting from zero. A message will indicate the partition number it belongs with field `streamPartition`. Most of the time this will be equal to zero.

It can be useful to think of partitions as sub-streams of sorts. Any message will get published to only of the partitions, and a subscriber needs to explicitly subscribe to each of the partitions separately. 

### timestamp