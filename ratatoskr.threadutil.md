# ratatoskr.threadutil

## daemon(func)

Decorator function. This basically makes the given function spawn a daemon thread and execute asynchronously. The function should not return any value, as this decorator will make the function return None.