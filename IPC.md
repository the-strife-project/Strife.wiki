Inter-process communication is done using a Message Passing Interface, as most microkernels do.

# Channels
The MPI jotaOS implements is based on the idea of channels. When two processes want to communicate with each other, a client performs `std::connect(PID_t target)`, and a server runs `std::listen(PID_t source=_MPI_ANY_SOURCE)`. Both procedures, available in the stdlib, return an `std::Channel` object, which will be used as long as the connection is up. A channel can be closed with `std::Channel::close()`.

A channel can be transferred from parent to child (exclusively) using `std::Channel::transfer(PID_t target)`; and the child must be listening with `std::listenTransfer()`, which returns the same `Channel` object, and the parent's is invalidated.

# Message passing
Once a channel has been established, messages are sent with `std::Channel::send<T>(T* data, size_t count=1, size_t tag=0)`, which returns a `bool` which is true if the channel is not closed by the receiver. They are received with `std::Channel::recv<T>(size_t count=1)`, which returns an object `std::Message<T>`, with a public attribute `tag`, and three methods: `get()`, that returns a reference to the contents, `getp()`, that returns a pointer to them, and `good()`, that returns true if the channel wasn't closed by the sender. `std::Channel::conclude()` is used when the receiver is done with the message, so that the reserved pages are freed.

There is also `std::Channel::directSend<T>(T* data, size_t count=1, size_t tag=0)`, returns the same as `send`, and doesn't copy any information, just mounts the pages which contain the data on the server process (RO + COW). It should only be used for big amounts of data. Also, the server should be trusted: when doing this operation, always assume the server has potential read access to all data of the client (stack and heap), and that, if it wants to, can block the other process forever. `directSend` will return when the server specifies the pages are no longer necessary, via `std::Channel::conclude()`. If the sender uses `directSend` and the receiver does not `conclude`, the sender will remain blocked forever.

All of these operations are templates, so a channel can send and receive any type of object as long as it uses only static memory. They are also synchronous, as some Jochen Liedtke's ideas are used.

Tag `~0` (aka `MPI_TAG_CLOSED`) is reserved in case there's a connection error (the other party closed the channel).

The accepted data type is set by the process who executes `recv`. If the one which runs `send` sends a different data type than expected (`count * sizeof(T)` values do not match), the client will be killed by the kernel, whether it was executing `send` or `recv`; a server will never crash because of this.

# Public names
In jotaOS, processes can have names which may not correlate to the binary name itself. A public name is set with `std::publish(const char* name)`, and any process can look up the PID using the name with `discover(const char* name)`, which returns an `std::Discovery`, an object with a public attribute `PID`, and a method `good()`, which returns whether the discovery was successful.

If a process tries to publish itself with an already registered name, it will be terminated. This way, all public processes should consider being started in [`init2`](https://github.com/jotaOS/jotaOS/wiki/init2).