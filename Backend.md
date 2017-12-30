There's a few backend tasks that can't be run directly from the web browser. These include sending emails and syncing to external services/batch operations (eg HelloSign).

Currently all of this code is located at https://github.com/d4l3k/nwhacks_util/tree/master/emaild. It runs off of a firebase backed distributed queue. You can inspect the individual items at `/admin/queue`.

Each entry has the following form once completed:
```
{
  args: { ... },
  finished: true,
  return: { ... },
  started: true,
  time: 1514512615627,
  type: "update_mailing_lists"
}
```

There's a wrapper element called `nw-job` that makes it a lot easier to call into these.
https://github.com/nwhacks/nwhacks2018_static/blob/master/components/nw-job.html

When a job gets queued it sits in the queue until the backend handles it and returns the results. Unfortunately, since this is asynchronous, if the backend goes down nothing happens and multiple jobs can get re-queued if the user attempts to try again.