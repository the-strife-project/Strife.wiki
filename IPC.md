Inter-process communication is done using a Message Passing Interface, as most microkernels do.

The MPI jotaOS implements is based on the idea of channels. When two processes want to communicate with each other, a client performs `std::connect(PID_t target)`, and a server runs `std::listen(PID_t source=_MPI_ANY_SOURCE)`. Both procedures, available in the stdlib, return an `std::Channel` object, which will be used as long as the connection is up. A channel can be closed with `std::Channel::close()`.

A channel can be transferred from parent to child (exclusively) using `std::Channel::transfer(PID_t target)`; and the child must be listening with `std::listenTransfer()`, which returns the same `Channel` object, and parent's is invalidated.

Once a channel has been established, messages are sent with `std::Channel::send<T>(T* data, size_t tag=0, size_t count=1)`, and received with `std::Channel::recv<T>(T* dest, size_t count=1)` (which returns `tag`). A message's `tag` can be received for later `recv` managing using `std::Channel::info<T>()`. All of them are templates, so a channel can send and receive any type of object as long as it uses only static memory.

`send`, `recv`, and `info` operations are all of them synchronous, as some Jochen Liedtke's ideas are used.

The accepted data type is set by that which executes `recv`. If the one which runs `send` sends a different data type than expected (`count * sizeof(T)` values do not match), the sender will be terminated.

In jotaOS, processes can have names which may not correlate to the binary name itself. A public name is set with `std::publish(const char* name)`, and any process can look up the PID using the name with `discover(const char* name)`, which returns an `std::Discovery`, an object with a public attribute `PID` and a public method `good()`, which returns whether the discovery was successful.

If a process tries to publish itself with an already registered name, it will be terminated. This way, all public processes should consider being started in `init2` (see [Boot sequence](https://github.com/jotaOS/jotaOS/wiki/Boot-sequence)).