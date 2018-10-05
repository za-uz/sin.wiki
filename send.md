```
sinpy/essico/send

Usage:
  send [-f ENDPOINT] -n ENDPOINTS

Options:
  -f ENDPOINT   Local Endpoint on which to bind to to get transactions. (PULL)
                Default is "ipc:///tmp/feeds/sin/send/0".
  -n ENDPOINTS  Endpoints (=neighbors), seperated by spaces, to PUBlish
                transactions to. Don't forget quotation marks.

Examples:
  send -f ipc:///tmp/feeds/sin/send/0 -n "tcp://10.0.0.10:14637 tcp://10.0.0.92:14637"
```

The send component publishes all transactions to the "neighbors". By executing
following lines in a loop.

```python
packet = sub_socket.recv()
for s in neighbor_sockets:
    s.send(packet)
```

In the current [sinpy][1] version, all neighbors have to be configured before
the program starts, but there will likely be some kind of interface to configure
them during runtime because otherwise API calls like `add-`, `remove` and
`getNeighbors` wouldn't be possible.

[1]: ./sinpy.md
