# SIN

SIN stands for "Scalable Iota Node". It is a Full Node consisting of multiple processes communicating with each other via 0MQ. SIN is language independent i.e. more resource intensive tasks can be executed by processes programmed in lower level languages that are running on bigger computers. The individual processes can run on the same computer but they don't have to. They could also run on 10 Raspberry Pi Zeroes enabling something similar to swarm nodes.

## ØMQ

ØMQ is a protocol built upon TCP. It supports a range of different [socket types][1] that all behave slightly different. To learn everything about them, I recommend reading "[The Guide][2]".

If two components run on the same computer, they can communicate over [IPC][9] instead of TCP. (IPC is a lot faster)

### PUSH - PULL socket types

The PUSH-PULL socket pair can be used to distribute tasks among a set of "workers". SIN uses these socket types for the [`pearldiver`][3]- and the `chck`-component.

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig5.png)][2]

### PUB - SUB socket types

PUB-SUB sockets in SIN are used to connect the `send`-component to the `recv`-component of a different node. The difference to normal PUB-SUB sockets (e.g. the picture) is, that in SIN, the `recv` binds and the `send` connects. This means, that there is one subscriber with multiple publishers connecting to it. I chose this approach because didn't want to bloat the code with too much neighbor checking. This means 

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig4.png)][2]

#### Topics

Using PUB-SUB sockets, you can subscribe to different topics.

In ØMQ a message like `"hello world"` is of the topic `"hello"`, also of the topics `"hel"` and `"hello wo"`. SIN could use this in a distributed database, where certain `database`-processes receive only transactions that start with certain Trits or Trytes.

### REQ - REP socket pair

SIN uses REQ-REP sockets for the connection between `chck` and `prst`. `prst` provides something like an [API for storing, retrieving and checking if transactions exist][4].

## Components

The base implementation of SIN has only 4 components:
* [recv][5]
* [chck][6]
* [prst][7]
* [send][8]

> TL;DR `recv` subscribes to `send` of a different node to get transactions, pushes them to one or more `chck`. `chck` stores the transactions into `prst` and forwards them to `send` which publishes them to `recv`-components of other nodes.

[1]: http://api.zeromq.org/2-1:zmq-socket
[2]: http://zguide.zeromq.org/page:all
[3]: https://iota.stackexchange.com/q/2171/10
[4]: https://link-to-prst-api.com/
[5]: https://link-to-recv.com/
[6]: https://link-to-chck.com/
[7]: https://link-to-prst.com/
[8]: https://link-to-send.com/
[9]: http://api.zeromq.org/2-1:zmq-ipc

