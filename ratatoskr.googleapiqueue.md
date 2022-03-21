# ratatoskr.googleapiqueue

Global singleton for queueing Google API requests at Google's preferred API request rate.

## __spawn_daemon(lamb)

Spawns the given lambda function as a daemon thread. All errors are ignored.

## __busy_waiter()

Function that defines the busy wait thread for the queue. Every 0.1 seconds, it takes one request from the queue and executes it.

## add_request_to_queue()