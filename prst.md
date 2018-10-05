```
prst

Usage:
  prst [-p ENDPOINT] [-d NAME]

Options:
  -p ENDPOINT   Local REP Endpoint of the prst component
                Default is ipc:///tmp/feeds/sin/prst/0
  -d NAME       Filename (and/or path) of the SQLite3 file
                DEfault is ./iota.db

Examples:
  prst -p tcp://10.0.0.10:12314 -d mainnet.db
```

The `prst` component stores all transactions, currently in a sqlite3 database
file.

# Interface

You communicate to the `prst` via a REQ socket. There are several kinds of
requests the component understands. They are distinguished by a prepended
string.

## Requests

* `"exist"`
  Takes 61 bytes (= 243 Quatrits) which represent a transaction hash
  Returns a single byte`"y"` if the transaction exists and `"n"` if it does
  not.
* `"store"`
  Takes 61 bytes (= 243 Quatrits) + 2005 bytes (= 8019 Quatrits) which
  represent a transaction and its hash.
  Returns `"y"` immediately after receiving the request.
* `"get"`
  Used to retrieve a transaction by its hash, maybe other features. Currently
  not implemented.

Returns `"e"` if something goes wrong.

