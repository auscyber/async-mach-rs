# async-mach-ports

[![Crates.io][crate-badge]][crate]
[![docs.rs][docs-badge]][docs]

Typed channels between unrelated processes on macOS, over Mach ports.

One process binds a well-known service name with the bootstrap server and holds a
`Receiver<T>`; any number of unrelated processes connect a `Sender<T>` to that name
and send it values. Values are encoded with `postcard`, which is why `T` is bounded
by serde's traits.

```toml
[dependencies]
async-mach-ports = "0.1"
```

## The shape of it

`std`'s channels, across process boundaries:

```rust,no_run
use async_mach_ports::{Receiver, RecvPort, Sender, SendPort};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct Request;
#[derive(Serialize, Deserialize)]
struct Response;

fn main() -> Result<(), async_mach_ports::Error> {
    futures_lite::future::block_on(async {
        // The daemon.
        let receiver = Receiver::<Request>::bind("com.example.service")?;
        let delivery = receiver.recv().await?;
        if let Some(reply) = delivery.reply {
            reply.send(&Response)?;
        }

        // A client, in some other process.
        let sender = Sender::<Request>::connect("com.example.service")?;
        let response: Response = sender.call(&Request).await?;

        // The same client with no executor to run on: same names, `_blocking`.
        let response: Response = sender.call_blocking(&Request)?;
        Ok(())
    })
}
```

Every operation comes in an async/blocking pair — `send`/`send_blocking`,
`recv`/`recv_blocking`, `call`/`call_blocking` — on the `SendPort` and `RecvPort`
traits, so a client with no executor to run on is a first-class case rather than an
afterthought.

## What it adds over a plain channel

- **`Reply` — send-once request/response.** A request can carry a receive right the
  service answers on exactly once. The right is consumed by the send, so the type
  system enforces what the kernel already does.
- **`Subscriber` — lasting event streams.** A value can carry a send right that
  outlives the message that delivered it, so a service can keep pushing events to a
  process that asked for them, and reap the ones that die.
- **A kqueue reactor.** `Receiver<T>` is a real `Future`/`Stream`: when the port is
  empty, `poll_next` registers the task's waker against a process-wide kqueue
  watching that port with `EVFILT_MACHPORT`, rather than parking a thread inside
  `mach_msg`.

Port rights are typed and owned (`RecvRight`, `SendRight`, `SendOnceRight`), with
`Drop` releasing them, so the usual Mach right-leak and double-release mistakes are
not expressible.

## Platform

macOS only. The crate is built on Mach ports, the bootstrap server, and kqueue's
`EVFILT_MACHPORT`; on any other target it fails to compile with a message saying so.

## Provenance

Extracted from the `mach_ipc` crate of
[paneru](https://github.com/Karinushka/paneru), where this code was originally
written. Both are MIT-licensed.

## License

MIT. See [LICENSE](LICENSE).

[crate]: https://crates.io/crates/async-mach-ports
[crate-badge]: https://img.shields.io/crates/v/async-mach-ports.svg
[docs]: https://docs.rs/async-mach-ports
[docs-badge]: https://docs.rs/async-mach-ports/badge.svg
