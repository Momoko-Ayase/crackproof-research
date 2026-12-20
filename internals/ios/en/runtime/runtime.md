---
description: "Virtualized initialization, protection worker threads and process termination paths."
icon: play
---

# Runtime

## Initialization

When the Mach-O image loads, the initialization table dispatches the virtualized wrappers. In the observed layout the wrappers execute sequentially on the main thread. The virtualized routines carry protection initialization and original application initialization logic; protection workers may be created during this phase.

## Protection runtime

The runtime includes several distinct termination paths. An early initializer check can terminate the process. Later a dispatch callback and protection workers can enter other termination routines. Some paths call process-exit routines; others corrupt their own execution state and result in a crash.

The paths occur at different stages of initialization and subsequent runtime activity. Their exact triggering conditions and integrity-check coverage remain unresolved.

See [Termination mechanisms](termination.md) for the observed exit and crash behavior.
