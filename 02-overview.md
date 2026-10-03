# Overview

From [Minecraft Wiki](https://minecraft.wiki/w/Chunk):

> A chunk is a 16×16 segment of a world. Chunks are the method used by the game to divide maps into manageable pieces.
> They are further divided in 16-block tall sections, which are also often called "subchunks".

You may know that some information is stored in a chunk, but not all of them. In fact, other than all blocks, there are
also structures, biomes, and world lighting information stored on a per-chunk basis. They are generated along with the 
terrain.
The works being done around chunks can be roughly divided into the following three parts, and they work together as a 
whole chunk system:

## Scheduling

If you ever started your game and wandered around, you may notice that only a small portion of the world is visible. If
further, you ever played it for a while, you may notice that only a small portion of the world is *active*. To save 
resources, the game only keeps a portion of world, around you **or something**, active, running game logics. Other parts
of them are invisible, or unloaded from the memory into the disk. 

This won't happen out of nothing, and we'll talk about these later.

## Generation

Outside the visible part, there are chunks that are already generated, or not fully generated, or not generated at all. 
In order to keep the generation speed acceptable, and to use your CPU more efficiently, various works are happening 
back the stage.

This won't happen out of nothing, as well, and, as well, we'll talk about these later.

## Serialization

Chunk information is stored together in a [region file](https://minecraft.wiki/w/Anvil_file_format), which is, to put it
simply, a group of 32*32 chunks, to make it compact and also faster to read or store. 

These are not that complex, but we may mention a bit of these later.
