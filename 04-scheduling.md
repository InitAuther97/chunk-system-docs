# Scheduling

Now we know how a chunk can be generated finitely without generating the whole world. However, when a player is walking
around, the game needs to load in new chunks. Without chunk unloading, the resource consumption will grow indefinitely,
and we end up with a OutOfMemoryError. So, we need to keep track of the chunks needed, and when not needed, we unload
them as fast as possible to reserve system resources.

## Laziness

Now our system can generate the requested chunk with as less effort as possible. However, we may not need all data of
the chunk to be in the memory of all the time. To save system resources, ideally we want the data of the chunk to be split
according to the statuses, unload part of them from the game as the required status goes down and load them back otherwise.

## Ticket

This system introduces `Ticket` to represent the need of a chunk. When a chunk is needed by the game / generation logic,
a `Ticket` is added to the position. Each `Ticket` comes with its **type**, `TicketType`, which represents the properties 
of the ticket, such as its lifespan. A ticket may have a lifespan and expire after some ticks, or be valid all the time 
until it's manually removed. Each `Ticket` also comes with an important concept, a **level**. 

A ticket represents only a *need* of the chunk. It doesn't mean that the chunk is already ready for a specific status. 
It won't trigger a chunk generation / loading. The chunk is only generated or loaded on demand when you need it. However,
it does control the unloading of the chunk directly.

The level controls the highest allowed status of all positions. At each position of a chunk there is a 
**highest allowed status**, which we later reference to in this chapter as $\bar{S}(C_i)$. $\bar{S}$ controls the unloading
of the chunk; the result for status above it is no longer valid and the chunk system is free to release the resource held
by higher statuses. Note that for now there is no resource to release when unloading all the way down, other than the chunk 
data itself.

But how does the level control the loading & unloading mechanism? Well, let's recall the pyramid-like shape when a chunk
is requested at the highest possible status $S_5$ from the last chapter:
```
                            -
                    - - - -   - - - -
                  -                   -
                -                       -
- - - - - - - -                           - - - - - - - -
```
Although the status requirement is defined on a per-chunk basis, the final shape of the status is only determined by the
chebyshev distance to the requested chunk and the requested status of the requested chunk if we know the pyramid in advance.

The status shape has a special property: for all positions in the grid, the surrounding chunks fit the requirement of its
current status. This is a natural property considering how we obtain the grid, with all chunks at its highest ever needed
status.

There is also a small interesting property from the grid. Assume we are considering the dependency grid of status $S_4$:

```                 
                   Here
                    |
                    |  
                    |       -
                    - - - -   - - - -
                  -                   -
                -                       -
- - - - - - - -                           - - - - - - - -
                         Grid 1
```

We mirror the grid from left to the right. This will provide a grid, where all chunks have a sub-optimal but fit status 
to generate the chunk on the axis to its current status. This is also obvious as all chunks are at its highest ever needed
status.

```                 
                   Here
                    |
                    |  
                    |       
                    -
                  -   -
                -       -
- - - - - - - -           - - - - - - - -
                 Grid 2
```

This is a good property as $\bar{S}$ can now be derived from chebyshev distance directly. It's suboptimal, but it's 
effective. From Grid 1, we define a level to status mapping $S(level)$ as below:

```                 
               ...5 4 3 2 1 0
                    |
                    |  
                    |       -
                    - - - -   - - - -
                  -                   -
                -                       -
- - - - - - - -                           - - - - - - - -
```

Then for all tickets $T:=(C_i, level)$, we define the level for all positions: 
$Level'(C_j) = min\{level + d(C_i, C_j) | (C_i, level) \in \mathbb{T}\}$.
$\bar{S}$ can be derived as $\bar{S}(C_i)=S(Level'(C_i))$.

We're nearly perfect, but it's still ill-defined. Since it's an infinite grid, $\sup_{C_i \in C}\{d(C_i, C_j) = +\infty\}$
and will overflow if $C_i$ gets too far away from any ticket. We cap $Level(C_j) = min\{Level_{max},Level'(C_j)\}$.
$\bar{S}$ is derived as $\bar{S}(C_i)=S(Level(C_i))$.

$\bar{S}(C_i)$ here is the upper bound of status $C_i$ could reach. Therefore, data for status higher than $\bar{S}(C_i)$
is definitely not needed and can be safely unloaded from the game. When the level reaches maximum level, no data is kept
in this position and data in this position can be safely unloaded from the system.

## Implementation

This part of code is from `DistanceManager`. `TicketStorage` is also part of this if you're above 1.21.3; Before 1.20.5
a concept of general status downgrade does not exist yet in the game and only controls the unloading when chunks reach
the lowest possible status. In the actual code `ChunkStatus#FULL` has a level of 33 instead of 0, since there are more
`FullChunkStatus` (which is only related to loading and ticking but unrelated to generation) above `ChunkStatus`. 
`DistanceManager` also tracks the minimum distance from players for all positions, which is used to track chunks needed
at `FullChunkStatus#ENTITY_TICKING` (within server view distance); level from tickets marked as for simulation, for 
tracking simulation distance; distance from players but within 8, which is used to track spawnable chunks.

The level here is updated by `chunkTicketTracker`. Its algorithm is complex and may take a long time when many ticket 
updates are pending. It's not possible to run a part of them to save time. A replacement implementation is proposed by 
[Moonrise](https://github.com/Tuinity/Moonrise) with less complexity and capable of running in concurrent. 
See `ThreadedTicketLevelPropagator` for more information.

The concept of "positions" here corresponds to `GenerationChunkHolder`, which maintains a `ticketLevel` at this position. 
The only difference being `updateFutures` in its implementation `ChunkHolder`, where holders with levels higher than or 
equal to that of `ChunkStatus#FULL` will be scheduled to load at the corresponding `FullChunkStatus` immediately.
