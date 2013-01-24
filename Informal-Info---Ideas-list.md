* use defer / recover whenever the pipeline runner invokes plugin methods to prevent poorly written plugins from bringing down the whole process

* for sending to multiple downstream aggregators, our first solution can be to specify two separately configured heka -> heka output plugins, each pointing to a separate server

* disk queuing (in both heka and in the clients, possibly) when the connection fails (or even when it doesn't) is an idea worth exploring, brings up many issues:
  * how do we specify policy re: which messages are kept, which we don't care about?
  * who handles processing the files for delivery when a connection is re-established? how do we handle time linearity, etc.?
  * how to we deal w/ duplicate messages?