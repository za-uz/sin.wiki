# Bundle Handling

There are a few approaches how bundle handling could be implemented. I decided
to use this approach:

![](https://imgur.com/QMLgNxl.png)

All transactions sent out by [`send`][1] are received by a new component
[`collect`][2]. It has a cache for transactions and stores them until it
receives a full bundle. Once it receives the last transaction of a bundle, it
sends the whole bundle to the [`validate`][3] component. This one checks the
signature, sum equality, etc. After this was checked, it makes modifications to
the database to store its results. The `validate` component, just like the
`chck` component can run in multiple processes on multiple computers.

The new [`prst`][4] component interfaces with `chck` just like the old one did but it
allows for some additional "API calls" that handle bundle relevant information.

The [`confirm`][5] component listens for milestones. If it receives one, it writes
confirmation relevant data to [`prst`][4].

[1]: ./send
[2]: ./collect
[3]: ./validate
[4]: ./bundles_prst
[5]: ./confirm
