# SIN

SIN stands for "Scalable Iota Node". It is a Full Node consisting of multiple
processes communicating with each other via 0MQ. SIN is language independent
i.e. more resource intensive tasks can be executed by processes programmed in
lower level languages that are running on bigger computers. The individual
processes can run on the same computer but they don't have to. They could also
run on 10 Raspberry Pi Zeroes enabling something similar to swarm nodes.

## ØMQ

ØMQ is a protocol built upon TCP. It supports a range of different
[socket types][1] that all behave slightly different. To learn everything about
them, I recommend reading "[The Guide][2]".

If two components run on the same computer, they can communicate over [IPC][4]
instead of TCP. (IPC is a lot faster)

### PUSH - PULL socket types

The PUSH-PULL socket pair can be used to distribute tasks among a set of
"workers". SIN uses these socket types for the [`pearldiver`][3]- and the
`chck`-component.

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig5.png)][2]

### PUB - SUB socket types

PUB-SUB sockets in SIN are used to connect the `send`-component to the
`recv`-component of a different node. The difference to normal PUB-SUB sockets
(e.g. the picture) is, that in SIN, the `recv` binds and the `send` connects.
This means, that there is one subscriber with multiple publishers connecting to
it. I chose this approach because didn't want to bloat the code with too much
neighbor checking. This means that there is one "Subscriber-Server" to which a
number of "Publisher-Clients" send their transactions to.

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig4.png)][2]

#### Topics

Using PUB-SUB sockets, you can subscribe to different topics.

In ØMQ a message like `"hello world"` is of the topic `"hello"`, also of the
topics `"hel"` and `"hello wo"`. SIN could use this in a distributed database,
where certain `database`-processes receive only transactions that start with
certain Trits or Trytes.

### REQ - REP socket pair

SIN uses REQ-REP sockets for the connection between `chck` and `prst`. `prst`
provides something like an
[API for storing, retrieving and checking if transactions exist][7].

![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig2.png)

## Components

The base implementation of SIN has only 4 components:
* [recv][5]
* [chck][6]
* [prst][7]
* [send][8]

They are connected to each other via ØMQ like this:

![](https://svgshare.com/i/8by.svg)

The REQ, REP, PUB, SUB, etc. represent ØMQ socket types. The sockets that have
a dot on their side of the line [`bind()`][9] the ones without a dot on their side
[`connect()`][10].

> TL;DR `recv` subscribes to `send` of a different node to get transactions,
pushes them to one or more `chck`. `chck` stores the transactions into `prst`
and forwards them to `send` which publishes them to `recv`-components of other
nodes.

## Modular approach

Generally speaking, all components are replacable, removable, interchangable.
If you want your fullnode to have another feature, you should be able to just
"plug in" a new component and it should work.

In my opinion, these components have the potential to replace IXI-Modules
because there are a lot of advantages to them. You don't have to code your
modules in a specific language. You just have to use ØMQ to send the result
of your computations onwards to the next component. If, for some reason, you
can't use ØMQ (e.g. because you need pure udp or ipc for speed) you can easily
make a proxy component that sits between your process and the SIN.

[1]: http://api.zeromq.org/2-1:zmq-socket
[2]: http://zguide.zeromq.org/page:all
[3]: https://iota.stackexchange.com/q/2171/10
[4]: http://api.zeromq.org/2-1:zmq-ipc
[5]: ./recv
[6]: ./chck
[7]: ./prst
[8]: ./send
[9]: http://api.zeromq.org/3-2:zmq-bind
[10]: http://api.zeromq.org/3-2:zmq-connect

