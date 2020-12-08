New stuff:
* rendered output should be more customize-able and possibly use some kind of "attributes" or "categories" for what kinds of things should be included or excluded
  * arbitrary user data should be embed-able (maybe from a config dependency?)

* we should produce a dependency graph (and populate with the info about what got loaded, use this as a better "describe")

For parallelizing jobs in a dependency tree (or graph), you basically can work your way to all leaf nodes by using recursion + a stack in the handler itself.

When you're finally a leaf, you should enque your work into some work dispatching engine which should block until complete

# Datazen Server

An individual storage entity should serve network clients and have an HTTP UI + API.

Load file system assets by URI?

Runtime state should be serializable

It should maybe also be an FTP server?