```
var appName = "My silly app!";
var myName = "Gav Would";

shh.post({ "from": eth.key, "topic": [ eth.fromAscii(appName) ], "payload": [ myName, eth.fromAscii("What is your name?") ], "ttl": 100, "priority": 1000 });

var replyWatch = shh.watch({ "filter": [ eth.fromAscii(appName), eth.secretToAddress(eth.key) ] });
// could be filter: [eth.fromAscii(appName), null] if we wanted to filter all such messages for this app, but we'd be unable to read the contents.

replyWatch.arrived(function(m)
{
	// new message m
	console.log("Reply from " + eth.toAscii(m.payload) + " whose address is " + m.from;
});

var broadcastWatch = shh.watch({ "filter": [ eth.fromAscii(appName) ] });
broadcastWatch.arrived(function(m)
{
	if (m.from != eth.key)
	{
		// new message m: someone's asking for our name. Let's tell them.
		console.log("Broadcast from " + eth.toAscii(m.payload).substr(0, 32) + "; replying to tell them our name.");
		shh.post({ "from": eth.key, "to": m.from, "topic": [ eth.fromAscii(appName), m.from ], "payload": [ eth.fromAscii(myName) ], "ttl": 2, "priority": 500 });
	}
});

// Use cases:
// No signature (from), no encryption (to): Anonymous broadcast; a bit like an anonymous subject-filtered twitter feed.
shh.post({ "topic": t, "payload": p });
// Signature (from), no encryption (to): Clear-signed broadcast; a bit like a normal twitter feed - anyone interested can see a particular identity is sendign particular stuff out to noone in particular.
shh.post({ "from": eth.key, "topic": t, "payload": p });
// No signature (from), encryption (to): Encrypted anonymous message; a bit like an anonymous drop-box - message is private to the owner of the dropbox. They can't tell from whom it is.
shh.post({ "to": recipient, "topic": t, "payload": p });
// Clear signature (from), encryption (to): Encrypted signed message; like a secure e-mail but advertising form whom it was sent. One identity tells another something - nobody else can read it. Everybody knows it came from the sender.
shh.post({ "from": eth.key, "to": recipient, "topic": t, "payload": p });
// Encrypted signature (sign), encryption (to): Encrypted signed message; like a secure e-mail. One identity tells another something - nobody else can read it. The recipient alone knows it came from the sender.
shh.post({ "from": eth.key, "to": recipient, "topic": t, "payload": p });

// Signature (from), encryption (to): Encrypted signed message; like a normal e-mail. One identity tells another something - nobody else can read it. The recipient knows it came from the sender.
var list = shh.createShared(eth.key, [ recipient1, recipient2 ]);
// ...which does...
// [BEGIN]
var keypair = eth.newKeyPair();
shh.post([ "from": eth.key, "to": recipient1, "topic": ["new_shared_key", recipient1], "payload": keypair.secret ]);
shh.post([ "from": eth.key, "to": recipient2, "topic": ["new_shared_key", recipient2], "payload": keypair.secret ]);
return keypair;
// [END]
shh.post({ "from": eth.key, "to": list, "topic": t, "payload": p });
// the "new_shared_key" topic is a sub-band topic (intercepted by the Whisper protocol layer) which takes the key and adds it to the key database.
// when a packet is addressed to list, it encrypts with list's public key.
// list is not generally used for signing.

// signature's message-hash is the hash of the PLAIN-TEXT message. sig is included in the actual packet.


// topic is constructed from a number of components - this simply compresses (sha3 + crop) and arranges into a final 256-bit crypto-secure hash.
// when composing filters, it's the same process. importantly, the same total number of components must be specified and in the same order.
// however, some may be substituted by a null: this acts like a wildcard for that portion of the topic.

// to filter on sender/recipient, they should be encoded within the topic by the sender.

```

Messages are formed by the RLP from a number of attributes:
```
[
  timestamp: u32,
  ttl: u32,
  [v: u8, r: u256, s: u256],
  topic: h256,
  payload: bytes,
  nonce: h256
]
```

Messages are forwarded favouring several attributes:
- The magnitude of the hash (interpreted as a BE-encoded value): the smaller, the higher the priority.
- The TTL: the smaller, the higher the priority.
- The size of the payload: the smaller, the higher the priority.
- If the signature is clear, then according to the magnitude of the address (interpreted as a big-endian encoded value): the smaller, the higher the priority.

Any messages that arrive with a `timestamp` after the present time are immediately discarded. Any messages whose `timestamp + ttl` is before the present time are also discarded.

