
*Note: * This is a draft and will be finalize ~Nov 21st.


### Goal
Facilitate multiple modes of communication over a generic transport, while also providing out-of-band control channels to both transport and sub-protocols. This provides an ideal protocol and groundwork for encrypted and multiplexed wireline communication which is robust and stochastic. Multiplexing is performed such that shared flows of data over the same connection cannot affect other flows anymore than what would be caused by normal network congestion.

### Overview
Messages are prefixed with variable RLP headers and delivered via multiplexed frames. RLPX builds upon (modifies) the existing DEVp2p Wire Protocol, adaptive message IDs, and the cpp-ethereum/ethereumx RLP-based RPC server. RLPX adds flow control, wireline encryption, and sub-protocol channels.

#### Changes
* move packet-type out of payload RLP
* header inserted between payload-size and payload
* the baseline protocol reserves the first packet type for future control frames
* each sub-protocol may reserve it's first packet type for control frames
* multiplexing strategy

Current DEVp2p packet: sync-token || payload-size || payload  
Current DEVp2p payload: [packet-type, ...]

DEVp2p over RLPX packet: payload-size || header || payload  
header of message frame: packet-type  
header of channel bytestream: channel-id  
packet-type of subprotocol messages: subprotocol-packet-type + subprotocol-offset + 1  
packet-type of subprotocol control messages: subprotocol-packet-type + subprotocol-offset  
header of first chunked message frame: [packet-type, message-id, total-payload-size]  
header of chunked message frames: [packet-type, message-id]  

*Details of multiplexing implementation are below*

#### Why?
TL;DR - DApp networking, security, privacy, performance, and fairness

The Ethereum platform provides (and requires) networking which is diverse and spans nearly all layers of the network stack (link, network, transport, session, presentation, application). For some applications bandwidth is more important than latency, latency is critical for others, and some will not care. Ethereum runs these protocols alongside another over a single connection, so it's necessary that a protocol defines a simple interface and implementation which can facilitate fair, fast, and secure communication.

Typically, the implementation is not a critical part of a network protocol. However as a platform Ethereum is able to expose the network to DApps. Accordingly, a consistent implementation is necessary for applications to have a standard and reliable mechanism for interfacing securely with other DApps.

#### Why not SPDY?
SPDY only supports TCP, depends on TLS, is geared towards multiplexing HTTP browser streams, and uses fixed rather than variable-length fields. RLPX is based on RLP which is variable length, is expected to function seamlessly over UDP, and doesn't cater to HTTP. 

#### What RLPX is and isn't.
RLPX will not specify features beyond what is necessary for encryption and flow control. Some examples of this are routing, flow direction, prioritization, and multicast. Complex schemes can be negotiated and implemented via sub-prototocols. The initial version of RLPX will have artificial flow control and concurrency constraints which will later become dynamic parameters with recommended defaults based on the network environment (cpu, network interface, memory, operating system, etc.).

#### Why RLP?
RLP is compact, fast, high entropy, and well-suited for network applications built on Ethereum.

#### What an implementation provides
* connect to remote host, port, and public key
* multiple protocols over a single connection
* encryption
* in-band ciphertext authentication (future)
* multiplexing
* application-layer serialization
* forward-compatibility (control messages, encryption, channels)
* fast network processing

Example modes of communication:
* full-duplex messaging (aka, "push")
* multiplexed streams (concurrent transfers)
* concurrent request/response protocols (RPC)

#### Terminology
* Endpoint (aka Host): Optional. Responsible for lifecycle of connections and accepting ingress connections.
* Connection (aka Session): Mux/demux and encryption. May be registered with a service.
* Message (aka Packet, Frame): Created by protocol, service, or application.
* Protocol: Implementation which processes and/or creates Messages. Protocols are registered-with and instantiated by a Service, instantiated and registered with a Connection, or, used in isolation.
* Service: A service may be registered to an endpoint and is able register itself with the connection to receive service-specific messages.

#### Connection lifecycle
* create endpoint with sub-protocol parameters, identity, and Node
* cryptographic handshake (single round-trip)
  * includes protocol and sub-protocol parameters

#### Message Structure

#### Multiplexing and prioritization
frame > chunked-frame

Outgoing frames are delivered in FIFO order unless they are chunked in which case a round-robin strategy is used to continue delivering frames and chunked messages. Thus, if there are 10 messages pending which aren't chunked, and there are 3 chunked messages (each composed of 10 chunks) pending, all 10 messages will be delivered before any of the chunked messages complete.

Channel frames have their own queue and a round-robin strategy is followed for delivering channel messages and normal messages. Channels are bytestreams and managed by the sub-protocol. 

Message-id and channel-id values are deterministically generated by the implementation and not the sub-protocol. The network implementation will generate these ids via iterative sha3 hashes of a seed, where seed = sha3(subprotocol-capability-rlp || ecdhe-shared-secret). Message ids are never exposed to the sub-protocol.

The maximum sub-protocol frame size is equivalent to the fixed maximum frame size (ex: 32KB) divided by the number of active sub-protocols (sub-protocols which have pending messages).
When > 1 channel-frames are pending the sub-protocol frame-size is reduced by 33% of the fixed maximum frame size.
When > 1 chunked-frames are pending the sub-protocol frame-size is reduced by 33% of the fixed maximum frame size.

When a message is popped off the queue it will be chunked if the payload size is greater than the current sub-protocol frame-size.

This effectively gives every sub-protocol 3 "pipes". One for messages, one for chunked messages, and one for channel messages. Prioritization should be handled via queueing strategies and is not a feature of the protocol or implementation.

#### Delivery strategy
Each sub-protocol has one queue for messages and one bytestream buffer for channels.

```
;; lock queues
let buffer_count = for (auto p: protos) +(p.q.size ? 1 : p.chanbytes.size ? 1 : 0)
let buffer_size = max-frame-size / buffer_count
let buffer_div = buffer_size * 0.33
let buffer_sizes[p] = for (auto p: protos): buffer_sizes[p] - (p.q.size ? buffer_div : 0) - (p.chanbytes.size ? buffer_div : 0)
let messages = top of each message queue, and buffer_sizes[p] from each channel bytestream
;; unlock queues

let bytes_sent = 0
static let underflow_subprotocol = 0
for each subprotocol:
  for each message, if message size > buffer_size[p], append to subprotocol chunked-queue

  if last message operation was chunked:
    if message is not chunked, send message, else ->chunk-message-queue
  if last message operation was not chunked:
    if chunked-queue has messages, ->chunk-message-queue
  ->chunk-message-queue = pop off top of queue, send chunk, if bytes remain, append to chunked-queue

  Send channel bytes (if they were set) and resize chanbytes, increment bytes_sent. 
  If message was sent, pop top item from it's queue (should be the same message), increment bytes_sent.
```

Important:
The size of each subprotocol's chunk-queue bytestream is available when messages are queued. TODO: logic for blocking when queue is overflowing (based on lesser of static concurrency limits or time; if pending chunk-queue bytes, minus largest item, is less than double max-frame-size then concurrency is fine; if pending chunk-queue bytes minus largest item is greater, then hard-limit concurrency; block queueing of message if overflowing).

Optional:
```
let underflow_bytes = max-frame-size - bytes_sent
If underflow_bytes > 0
  iterate each subprotocols message queues, channel bytestream, starting with underflow_subprotocol 
    if underflow_bytes > 0
      send message if size < underflow_bytes, or send underflow_bytes of channel bytestream if > 0; decrement underflow_bytes; set underflow_subprotocol

;; network will note end of each cycle for crypto layer (used for authentication)
```

#### RLPX Control Frames


#### Channel Message


#### Noise



#### Recommended Reading
* [SPDY Protocol Spec V3](http://www.chromium.org/spdy/spdy-protocol/spdy-protocol-draft3-1)
* [The BitTorrent Protocol Specification](http://www.bittorrent.org/beps/bep_0003.html)
* [Queues Don't Fix Overload](http://ferd.ca/queues-don-t-fix-overload.html)
* [Amazon's Dynamo](http://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
