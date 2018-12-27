### Storing a job

> **Tip:** only this functionality is likely to be implemented in another language driver

A *job* hash is saved into Redis with an unique UUID at `"jobs:<uuid>"` key after [`Onyx::Background::Manager#enqueue`](https://api.onyxframework.org/background/Onyx/Background/Manager.html#enqueue%28job%3AJob%2C%2A%2Anargs%29-instance-method) call:

```crystal
manager = Onyx::Background::Manager.new
manager.enqueue(Jobs::Nap.new, in: 5.minutes)
```

Key | Example | Description
--- | --- | ---
que | default | The job's queue
cls | Jobs::Nap | The job's class, should be available in the Worker program
arg | {"sleep":1} | The job's arguments, usually a JSON string
qat | 1545906554934 | The time the job's been queued at
pat | 1545906870368 | The time the job's been scheduled to be processed at (none if immediate)

The job UUID is also pushed to the `"ready:<queue>"` list or `"scheduled:<queue>"` sorted set (with score equal to scheduled time in milliseconds) for further processing.

### Working

When an [`Onyx::Background::Worker`](https://api.onyxframework.org/background/Onyx/Background/Worker.html) runs, its Redis client name is set to `"onyx-background-worker:<queues>"` (with comma-separated queues this worker is watching). It then `BLPOP`s the `"ready:<queue>"` list and spawns a separate fiber with a new instance of Redis client (it's pooled internally for better performance) for every popped job UUID.

This fiber's Redis client name is set to `"onyx-background-worker-fiber:<worker_client_id>"`. Afterwards it saves an unique *attempt* hash for a particular job at `"attempts:<attempt_uuid>"` key, which looks like this:

Key | Example | Description
--- | --- | ---
sta | 1545907080109 | The time the attempt was started at
job | d62f4c9a-... | The job's UUID
wrk | 342 | The fiber's Redis client ID
que | default | The actual processing queue

And adds the attempt UUID to the `"processing:<queue>"` set.

Thereafter, in case of successful job processing, the attempt is updated with finished at and processing time values:

Key | Example | Description
--- | --- | ---
fin | 1545907080110 | The time the attempt was finished at
tim | 1.0 | The job processing time, in milliseconds

If the job raised an error, the attempt is updated with these values:

Key | Example | Description
--- | --- | ---
fin | 1545907080110 | The time the attempt was finished at
tim | 1.0 | The job processing time, in milliseconds
err | IndexOutOfBounds | The unhandled exception class

The attempt UUID is then removed from the `"processing:<queue>"` set and added into `"completed:<queue>"` or `"failed:<queue>"` sorted set (with score equal to current time in milliseconds) depending on the result.

### Watching

[Onyx::Background::Watcher](https://api.onyxframework.org/background/Onyx/Background/Watcher.html) is used to watch for stale attempts (which workers are offline) and move jobs from the `"scheduled:<queue>"` sorted set to the `"ready:<queue>"` list:

```crystal
require "onyx-background"

watcher = Onyx::Background::Watcher.new
watcher.run
```

The watcher loops every *interval* (defaults to 1 second) and does the following:

1. Gets all the clients list from Redis and compares it with attempts stored in the `"processing:<queue>"` set. If an attempt's fiber client ID (the `"wrk"` key) is not found in the list of active clients, it's considered stale then and fails with a `"Worker Timeout"` error
2. Gets all jobs from `"scheduled:<queue>"` sorted set which have a score less than `Time.now.to_unix_ms` and moves them to the `"ready:<queue>"` list.

> ⚠️ **Note:** in case of multiple watchers watching the same queue, a duplication error may appear!

For a deeper understaing of the architecture, feel free to dive into the source code, it's quite well documented!