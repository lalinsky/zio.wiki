## Issues

- The kqueue backend is sketchy, it sometimes behaves strangely in `.no_wait` mode.
- `xev.Completion` is huge. It would be much nicer if it worked the other way around, e.g. `xev.Completion` would contain an `op` enum, and `xev.TimerCompletion` would contain `xev.Completion`. We would store `*xev.Completion` in the queue, which each operation can use `@fieldParentPtr` on. Due to how our coroutines work, we don't really need to store copies of the completion.