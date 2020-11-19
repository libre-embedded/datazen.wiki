For parallelizing jobs in a dependency tree (or graph), you basically can work your way to all leaf nodes by using recursion + a stack in the handler itself.

When you're finally a leaf, you should enque your work into some work dispatching engine which should block until complete
