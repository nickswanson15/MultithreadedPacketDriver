# Multithreaded packet driver

A C driver connects application threads to a simulated network device. Two POSIX worker threads share a fixed supply of packet descriptors. The interesting constraint is on the receive path. When a packet arrives, the device needs another descriptor before the application can take the full one.

[Driver implementation](packetdriver.c) · [Application interface](packetdriver.h) · [Original design diagram](diagram.pdf)

## Following a packet

```text
application ──► outbound queue ──► send worker ──► device
                                                    │
application ◄── queue for PID ◄── receive worker ◄──┘
```

**Sending.** An application enqueues a descriptor. The send worker takes it from the queue, tries the device up to ten times and recycles the descriptor. A successful enqueue tells the caller that the driver accepted the packet. The device can still fail to transmit it.

**Receiving.** The receive worker waits for the device to fill a registered descriptor. It looks for a spare in the local pool, then in the shared descriptor store. When it finds one, it registers the spare before routing the completed packet to its destination process.

## What happens under load

| Resource | Capacity | Behavior at the limit |
| --- | ---: | --- |
| Outbound queue | 10 packets | The blocking call waits for space. The nonblocking call returns 0. |
| Incoming queue | 2 packets per process | If both slots are full, the driver recycles the newly arrived descriptor. |
| Local pool | 4 descriptors | The driver returns surplus descriptors to the shared store. |

Suppose process 3 stops reading while process 4 keeps up. The third packet waiting for process 3 can be dropped without filling process 4’s queue. If both sources of spare descriptors run dry, the driver reuses the device’s current descriptor and loses its contents. This second case can affect any destination.

## Checking the source

With a C compiler and POSIX thread headers, run this from the repository root.

```sh
cc -std=gnu11 -Wall -Wextra -pthread -fsyntax-only packetdriver.c
```

The [Makefile](Makefile) links against the supplied course harness and library. The included `testharness.o` is an x86-64 Linux object. On a compatible system, `make -B mydemo` forces a rebuild of the driver and relinks it even when a prebuilt copy exists. Use `make -Bn mydemo` to preview the commands.

The [original report](report.txt) records occasional packet loss. It does not measure a loss rate or throughput.

[Nick Swanson](https://www.linkedin.com/in/nickswanson15) · [More projects](https://nickswanson15.github.io/projects/)
