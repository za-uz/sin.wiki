```
recv

Usage:
  recv [-t ENDPOINT] [-f ENDPOINT]

Options:
  -f ENDPOINT   Local endpoint on which to listen for PUB connections.
                Default is "tcp://*:14637". I.e. Listen on tcp port 14637.
                More info here: http://api.zeromq.org/4-2:zmq-bind
  -t ENDPOINT   Local endpoint to PUSH transactions to.
                Default is ipc:///tmp/feeds/sin/recv/0
                More info here: http://api.zeromq.org/4-2:zmq-connect

Examples:
  recv -f tcp://*:14637 -t ipc:///tmp/feeds/sin/recv/0
```

The `recv` component is responsible for introducing transactions to the
network. Honestly, it's just a proxy between the `send`s of other nodes and the
`chck`s of this node.

Basically, all it does is executing the following line of code in a loop:

```python
push_socket.send(sub_socket.recv())
```

