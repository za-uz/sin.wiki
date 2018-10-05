The `rest_api` component processes API calls from users or wallets. It behaves
exactly like the REST API of the IRI, otherwise SIN wouldn't be compatible with
existing wallet software, etc.

For `getNodeInfo`

For `getNeighbors`, `addNeighbors` and `removeNeighbors`, `rest_api` has to
have a connection to the REP Endpoint of `send` (currently not implemented).

For `broadcastTransactions`, `rest_api` sends the transactions to the `recv`
component. In this way, the transactions received from the REST API have to
undergo the same checks as all other transactions.

For `attachToTangle`, the `rest_api` component is connected to a `pearldiver`
component. Ideally, this `pearldiver` component runs the computations in
multiple processes, possibly multiple computers or even on FPGAs and ASICs by using [an interface like this](https://gitlab.com/brunoamancio/remotePoW).

![Kill switch task ventilator and sink](https://raw.githubusercontent.com/booksbyus/zguide/master/images/fig19.png)

The "task" would be to find a nonce so that the transaction hash ends with 14
(MWM) zeroes. The ventilator and sink would both be a `diver_manager`. The
workers would be the individual `pearldivers`.

![Architecture with  REST API](https://svgshare.com/i/8aL.svg)
![Architecture with interface](https://svgshare.com/i/8cm.svg)


