# Scheduling

Now we know how a chunk can be generated finitely without generating the whole world. However, when a player is walking
around, the game needs to load in new chunks. Without chunk unloading, the resource consumption will grow indefinitely,
and we end up with a OutOfMemoryError. So, we need to keep track of the chunks needed, and when not needed, we unload
them as fast as possible to reserve system resources.

## Ticket

This system introduces `Ticket` to represent the need of a chunk. When a chunk is needed by the ticking logic, a `Ticket`
is added to the position. Each `Ticket` comes with its **type**, `TicketType`, which represents the properties of the ticket,
such as its lifespan. A ticket may have a lifespan and expire after some ticks, or be valid all the time until it's manually
removed. Each `Ticket` also comes with an important concept, a **level**. 

The level is what controls the highest allowed status of all chunks. At each position of a chunk there is a 
**highest allowed status**.


