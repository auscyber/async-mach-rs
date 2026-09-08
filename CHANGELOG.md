# Changelog

## 0.3.0

Breaking. The crate no longer chooses a serialisation format; the caller does.

### The format is now a parameter

Every type that carries messages gained a codec type parameter, and the two
constructors take a value of it:

```diff
-let receiver: Receiver<Request> = Receiver::bind("com.example.service")?;
+let receiver: Receiver<Request, MessagePack> = Receiver::bind("com.example.service", MessagePack)?;

-let sender: Sender<Request> = Sender::connect("com.example.service")?;
+let sender: Sender<Request, MessagePack> = Sender::connect("com.example.service", MessagePack)?;
```

`Receiver<T>`, `Sender<T>`, `Delivery<T>`, `Reply` and `Subscriber` are now
`Receiver<T, C>`, `Sender<T, C>`, `Delivery<T, C>`, `Reply<C>` and
`Subscriber<C>`.

Implement `Codec` for whatever format you already use — the trait is two
methods, and the crate ships no implementations and no feature flags naming a
format. That is deliberate: a channel between two processes is only typed if
both agree, and which format they agree on is not this crate's business. It
also keeps `serde_json`, `rmp-serde`, `postcard` and friends out of the
dependency tree of anyone who does not want them.

Note that not every format can carry every message: a codec whose encoding
needs to know a sequence's length up front will refuse `#[serde(flatten)]` and
untagged enums. That is a property of the format, reported as
`Error::Encode`, not of the transport.

### Added

- `Codec`, the trait above.
- `Receiver::try_recv`, which takes a message if one is queued and otherwise
  answers `Error::WouldBlock` — for a caller doing its own waiting.
- `Receiver::decode_message`, which parses a message the caller already
  received. A host with its own run loop (a `CFRunLoop` `CFMachPort`, say)
  does the `mach_msg` itself and never gets to call `try_recv`; this is how
  such a host still gets a typed value without reimplementing the trailer and
  out-of-line handling.
- `Receiver::as_raw_port` and a `mach_port_t` re-export, so a foreign reactor
  can watch the port it is going to be handed messages from.
- `Receiver::codec`, borrowing the codec the receiver was built with.

### Changed

- `Error` gained `Encode` and `Decode`, replacing the format-specific error
  the crate used to surface.
