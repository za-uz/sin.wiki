# SIN

SIN stands for "Scalable Iota Node". It is a Full Node consisting of multiple processes communicating with each other via 0MQ. SIN is language independent i.e. more resource intensive tasks can be executed by processes programmed in lower level languages that are running on bigger computers. The individual processes can run on the same computer but they don't have to. They could also run on 10 Raspberry Pi Zeroes enabling something similar to swarm nodes.

## ØMQ

ØMQ is a protocol built upon TCP. It supports a range of different [socket types][1] that all behave slightly different. To learn everything about them, I recommend reading "[The Guide][2]".

### PUSH - PULL socket types

The PUSH-PULL socket pair can be used to distribute tasks among a set of "workers". SIN uses these socket types for the [`pearldiver`][3]- and the `chck`-component.

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig5.png)][2]

### PUB - SUB socket types

PUB-SUB sockets in SIN are used to connect the `send`-component to the `recv`-component of a different node. The difference to normal PUB-SUB sockets (e.g. the picture) is, that in SIN, the `recv` binds and the `send` connects. This means, that there is one subscriber and multiple publishers connecting to it.

[![](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig4.png)][2]

#### Topics

Using PUB-SUB sockets, you can subscribe to 

[1]: http://api.zeromq.org/2-1:zmq-socket
[2]: http://zguide.zeromq.org/page:all
[3]: https://iota.stackexchange.com/q/2171/10

## Components