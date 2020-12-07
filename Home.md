New stuff:
* possible bug - we need to make sure changing (i.e. re-naming) a file is detected corretly (example: renamed a file in "variables" and we didn't trigger change)
* we should produce a dependency graph (and populate with the info about what got loaded, use this as a better "describe")
* allow "comments" to be added to rendered files, this could allow auditing if render outputs were modified (if we added a command) and it could let us leave manual mods alone
  * it should use the datazen version as well
* more generally the comments let us provide a better UX with generated files

For parallelizing jobs in a dependency tree (or graph), you basically can work your way to all leaf nodes by using recursion + a stack in the handler itself.

When you're finally a leaf, you should enque your work into some work dispatching engine which should block until complete

# Datazen Server

An individual storage entity should serve network clients and have an HTTP UI + API.

Load file system assets by URI?

Runtime state should be serializable

It should maybe also be an FTP server?