# ChunkSource

When you dive into `Level` and look for chunk accessors, you can see that all `getChunk` goes into `ChunkSource`.

`ChunkSource` is the interface responsible for chunk management. On the server side it's implemented by `ServerChunkCache`.
Everything related to chunks' lifecycles are located here, so we'll be mainly talking about things related to here. Try
hang around and get yourself familiar. If you can't, don't worry, you'll be familiar with this later.

You can find things like level lighting, chunk access, chunk ticking, chunk serialization and entity management here.
We'll focus mainly on concepts from now, but you still need to refer to the code from time to time, and I'll make sure you
know where we're now.

It is complex. but we'll break it down into individual parts in the following content, which will make it clear.****

## Scheduling

When you create or enter a world, the game keeps some chunks around you loaded and ticking. It's a dynamic region: when
you walk around, the chunks far in front of you are loaded and visible and later begin ticking, and the chunks far behind
you become invisible and eventually unloaded from the memory into the disk. This range is controlled by server side
view distance and simulation distance. Other than player loaded chunks, there are also force-loaded chunks or chunks loaded
by portals, or chunks requested by game logic for some unknown reasons, that are not loaded when required.

The core controlling logic is located within `DistanceManager` and its implementation in `ChunkMap`. If you are in 1.21.3
or later, `TicketStorage` is also a core component of this system.

### Ticket

This system introduces `Ticket` to represent the need of a chunk. When a chunk is needed by the ticking logic, a `Ticket`
is added to the position and keeps the chunk valid. Each `Ticket` comes with its **type**, `TicketType`, which represents
the properties of the ticket, such as its lifespan. A ticket may have a lifespan and expire after some ticks, or be valid
all the time until it's manually removed. Each `Ticket` also comes with an important concept, a **level**. 
