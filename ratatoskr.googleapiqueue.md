# ratatoskr.googleapiqueue

Global singleton for queueing Google API requests at Google's preferred API request rate. Starts a daemon thread responsible for executing a Google API request at 10 requests/second. To be used for fire and forget requests.

## __spawn_daemon(lamb)

Spawns the given lambda function as a daemon thread. All errors are ignored.

## __busy_waiter()

Function that defines the busy wait thread for the queue. Every 0.1 seconds, it takes one request from the queue and executes it.

## add_request_to_queue(req)

Adds a Google API request to the request queue.