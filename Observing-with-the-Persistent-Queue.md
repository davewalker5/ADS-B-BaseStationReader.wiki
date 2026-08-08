ADS-B BaseStation Reader uses a durable, file-backed queue to separate aircraft observation from database writing. This allows an observation to be captured safely even when SQLite cannot process persistence requests as quickly as they are generated.

For a long or busy observation, it is useful to treat capture and persistence as two separate activities:

1. Capture the observation safely in the persistent queue
2. Write the queued data to the database, either during the session, when the session stops, or later with the Spool Replayer

The recommended observing configuration allows the database writer to process as much queued work as it can during tracking, without making completion of that work a prerequisite for ending a long observation. The way the remaining queue is handled when tracking stops differs between the integrated UI and the terminal application.

## Recommended Settings

Use `FlushWhileActive = true` for both applications so that the database writer processes queued work throughout the observation. Configure `FlushOnStop` according to the application's end-of-session workflow:

| Application          | `FlushWhileActive` | `FlushOnStop` |
| -------------------- | ------------------ | ------------- |
| Integrated UI        | `true`             | `true`        |
| Terminal application | `true`             | `false`       |

The writer may keep pace with the observation or a backlog may still develop during a busy session. A non-empty queue is therefore not necessarily an error and does not indicate that observation data has been lost.

Tracked-aircraft lifetime boundaries are calculated from the timestamps carried by consecutive observations. Delaying a flush or replaying an older queue therefore does not create additional aircraft lifetimes merely because persistence occurs later.

## Why Use Deferred Persistence?

During a long airport observation:

- Many aircraft may be observed.
- Large numbers of aircraft, position, and position-density records may be generated.
- The database writer may not always process those records as quickly as they are generated.
- A substantial queue may remain when observing finishes.

The application should persist as much data as it can while tracking continues, but the time-critical task is capturing the observation. Once a persistence request is safely stored in the durable queue, its database write can be completed separately if necessary.

> **Protect the observation first; finish the database housekeeping when it is convenient.**

This approach is particularly useful when observing away from home. The observer can decide whether it is practical to wait for the database to catch up or whether the remaining work should be completed later.

## Using the Integrated UI

### Configuration

| Application settings key | Command-line option | Docker Compose environment variable     | Value  |
| ------------------------ | ------------------- | --------------------------------------- | ------ |
| `FlushWhileActive`       |                     | `ApplicationSettings__FlushWhileActive` | `true` |
| `FlushOnStop`            |                     | `ApplicationSettings__FlushOnStop`      | `true` |

### Stopping an Observation

With `FlushWhileActive` enabled, the writer drains persistence requests throughout the session whenever it can. When **Stop Session** is selected:

- If the queue is empty, the session stops immediately
- If entries are pending and `FlushOnStop` is enabled, the UI offers **Later** or **Flush now**
- **Later** completes the stop and retains the pending entries on disk
- **Flush now** drains the queue and displays progress
- **Cancel flush** stops the drain safely and leaves all unprocessed entries in the queue

The UI therefore gives the observer control at the point when the size of any outstanding queue is known. A small queue may be convenient to flush immediately; a large queue can be retained and replayed later.

Choosing **Later**, or cancelling an in-progress flush, does not discard the observation. Entries that have not yet been processed remain in FIFO order in the durable spool.

See the section on the _Integrated UI Live Tracker_ for the complete stop-session workflow.

## Using the Terminal Application

### Configuration

| Application settings key | Command-line option | Value   |
| ------------------------ | ------------------- | ------- |
| `FlushWhileActive`       |                     | `true`  |
| `FlushOnStop`            |                     | `false` |

### Stopping an Observation

The terminal application does not offer the UI's interactive **Later** or **Flush now** choice. With `FlushWhileActive` enabled, it processes queued work throughout the observation. With `FlushOnStop` disabled, it does not force the remaining queue to drain when tracking ends.

Any unprocessed entries remain safely in the spool and can be replayed later. This prevents the observer from having to wait for a potentially large backlog before leaving the observation site.

The normal terminal workflow is therefore:

```text
Observe while the writer processes queued persistence requests
   ↓
Stop the observation
   ↓
Retain any outstanding entries in the durable queue
   ↓
If entries remain, process them later with the Spool Replayer
```

This is a deliberate trade-off: the terminal application exits promptly, but the observer is responsible for processing any remaining spool entries later.

See the section on the _Console Application_ for general terminal usage.

## After the Observation

A non-empty persistent queue is not necessarily an error. With deferred persistence it may simply mean:

> The observation has finished, its data has been captured safely, and some database persistence remains to be completed.

For the integrated UI, entries may remain because **Later** was selected or an active flush was cancelled. For the terminal application, entries may remain because `FlushOnStop` is deliberately disabled for long observing sessions.

The standalone _Spool Replayer_ can process these entries after the tracking application has stopped. Do not run it at the same time as a Terminal or Tracker Hub instance that uses the same spool and database.

See the section on the _Spool Replayer_ for the replay procedure and command-line reference.

## Configuration Summary

| Application          | `FlushWhileActive` | `FlushOnStop` | End-of-session behaviour                                                                                          |
| -------------------- | ------------------ | ------------- | ----------------------------------------------------------------------------------------------------------------- |
| Integrated UI        | `true`             | `true`        | Persists throughout the session, then offers a choice between retaining the remainder and flushing it immediately |
| Terminal application | `true`             | `false`       | Persists throughout the session, then retains any remainder for later replay                                      |

This separates the time and place at which aircraft are observed from the time and place at which every resulting record is finally written to SQLite, while preserving the queued work between application runs.
