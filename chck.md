```
chck

Usage:
  chck [-f ENDPOINT] [-t ENDPOINT] [-p ENDPOINT]

Options:
  -f ENDPOINT   Endpoint from where to PULL transactions from.
                Default is ipc:///tmp/feeds/sin/recv/0
  -t ENDPOINT   Endpoint to PUSH transactions to.
                Default is ipc:///tmp/feeds/sin/send/0
  -p ENDPOINT   REP Endpoint of the prst component
                Default is ipc:///tmp/feeds/sin/prst/0
Examples:
  chck -t ipc:///tmp/feeds/sin/mnky/0
```

The `chck` component checks all transactions it pulls from the `recv` component
for three criterias:

* Is the timestamp within a certain timespan i.e. after the last snapshot and before two hours in the future?
* Did the transaction issuer perform the proof of work with the correct difficulty?
* Do I already know about this transaction?

All transactions that meet these criterias are:

1. sent to the `prst` component with a request to store them
2. forwarded to the `send component

Because `chck` has to hash all transactions, it is the one component that uses
the highest amount of processing power. Therefore, it can be started multiple
times to run on multiple cores of the same machine or it can even be started on
multiple computers.
