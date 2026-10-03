# Generation

## Dependency

The fact is that, although we divide world into chunks, we cannot generate each chunk individually. If you actually play
the game, it's obvious that world generation can often cross two or several chunks. Structures like houses in villages, 
ship wrecks, end city and so on often span multiple chunks. So, we need a way to make world generation work across chunk
border. Also, when a structure spans multiple chunks, the game needs to know a list of structures contained in a chunk 
for other needs. So, we also need a way to make a chunk depends on part of the other chunks' generation results. 

This breaks the simple thought of generating each chunk individually apart, as now it seems that the generation tasks 
will depend on other chunks, and other chunks will then depend on other chunks, and now everything is connected so you
can only run it in a chain. Since everything is depended, there is no clue where you should start off. Or, is it really
the case? In fact, no. With adequate restrictions and abstractions on the generation tasks, we can still run the world 
generation without giving up too much functionality or suffering from heavy redundant computation. 

It is obvious that the world generation runs in a procedure. So, there is things that will happen first, and things that
will happen next. We put everything that may need some information after the computation of the information and properly
disassemble them into several procedures. For example, if we limit the maximum size of a structure to at most 8\*8 chunks,
a way is you should first determine where the corner of a structure can be in a chunk. After that, you collect all 
structures that may generate within a specific chunk from its surrounding chunks with radius 8, which is a 17\*17 range. 
This gives you knowledge about structures that should appear in this chunk. Here we disassembled the procedure into two
sub procedures: the determination of structure corner in this chunk, and the determination of structure that may span 
this chunk, which depends on the result of the former one in a radius=8 range.

A key insight is that the world generation can be *local*: generating a chunk only requires information from surrounding 
chunks to make it work well. When generating a chunk, you possibly read some information from the surrounding chunks,
and optionally put some blocks into this and surrounding chunks. Generating a chunk does not require information from 
some random far-away chunks or put blocks into random far-away chunks.

Another key insight is that you don't need everything be ready in the surrounding chunk when you are generating this 
chunk. To determine the height of a structure laying across the chunks, you typically only need to know the surrounding 
chunks' surface heights, instead of a very ready, well populated chunk: you don't really need other stuffs.

With this locality, by limiting the range a specific chunk generation can affect, splitting into multiple stages and 
properly arrange dependencies across chunks in different stages, the world generation now seems finite and won't chain 
infinitely into very far places.

Vanilla does exactly this by modifying the individual chunk generation approach with restrictions that enable finiteness.
To put it specifically, it divides task into parts that have different **requirement**s of surrounding chunks, sorted them
in an order and defines a **block state write radius** for each part to enforce locality.

The result of this split is that, instead of a "fully generated or empty" property, the chunk has a "status" property,
marking its current position in the pyramid so the generation can continue on demand instead of discarding intermediate
data.

## Chunk Status

The chunk generation task is split into multiple stages. These stages are defined in `ChunkStatus`. Works done on each 
stage and the order of the stages and other properties are defined in `ChunkPyramid`. World generation is still modelled
as a per-chunk generation task, but with extra properties modelling the above dependency requirements. The **requirements** 
define the radius of chunks and their target status required to run generation task for this chunk. **Write radius**
specifies a radius where chunks within this range are modified during the generation of a given chunk at this stage.
All chunks begin at the lowest status in a generation pipeline.

Unless otherwise specified, for a specific chunk to reach a chunk status in the pyramid does not require any neighbor 
chunk to reach a specific status, and does not change the block state in any chunk.

Given a chunk pyramid $P:=(S_0, S_1, ..., S_n)$ where $S_i$ denotes the i-th status the chunk will reach, $R(S_i):S \to 
\{S_j \in P | (S_j, \mathbb{N}^*)\}$ denotes all requirements of status S and $WR(S_i):S \to \mathbb{Z}$ denotes the write
radius of status $S_i$, where $\mathbb{N}^*$ denotes positive integers and $\mathbb{Z}$ denotes all integers.

We use $C_i:=(x_i, y_i)$ to denote a specific chunk where $x_i$ and $y_i$ is its chunk coordinate and $S(C_i)$ to denote 
its current chunk status. We also use $NB(C_i, n):=\{C_j | |x_j - x_i| \le n, |y_j - y_i| \le n\}$ to denote chunks within a 
radius of $n$ from $C_i$. It is obvious that $NB(C_i, n) = \emptyset, n \lt 0$.

It is obvious that, for a given chunk $C_i$ generating at status $S_i$, these facts held:
1. $S(C_i)=S_{i-1}$. The chunk status progresses in the order defined by chunk pyramid $P$.
2. $\forall (S_j, n) \in R(S_i)$, it is always held as a prerequisite that $j \lt i$. Otherwise, world generation
   cannot begin reasonably and will soft-deadlock as neighbor chunks may require each other to progress first.
3. $\forall (S_j, n) \in R(S_i), \forall C_m \in NB(C_i, n), S_k = S(C_m)$, 
   it is guaranteed by the chunk system that $k \ge j$. This means that all requirements are fulfilled before generation.
4. $\forall C_j \in NB(C_i, WR(C_i))$, the chunk system guarantees that you can write block states into them. For any
   chunk other than these, no writes are allowed and will be filtered out from all writes.

The chunk system scheduler also guarantees extra contracts, such as follows:
1. $\forall (S_j, n) \in R(S_i), \forall C_m \in NB(C_i, n), S_k = S(C_m)$, it is guaranteed by the chunk system that the
   chunk is immediately and always available at status $S_k$ during the generation task. This removes unnecessary waits 
   on the worldgen worker.

Let's assume we have a ChunkPyramid with the following arguments: $P=(S_0, S_1, S_2, S_3, S_4, S_5)$, where 
$R(S_2) = \{(S_1, 8)\}$, $R(S_3) = \{(S_2, 1)\}$, $R(S_4) = \{(S_1, 8), (S_3, 1)\}$, $R(S_5) = \{(S_4,4)\}$, and draw a grid, 
with numbers at the center of the grid representing the highest reached chunk status during the generation of chunk $(0, 0)$
from $S_0$ to $S_5$, which will give us something like this:
```
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 3 3 3 3 3 3 3 3 3 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 5 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 4 4 4 4 4 4 4 4 4 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 3 3 3 3 3 3 3 3 3 3 3 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```
If we take the number as the surface height of the (x,z) plane and derive y value from this, when looking from x+ to x-,
it will look like this:
```
                            -
                    - - - -   - - - -
                  -                   -
                -                       -
- - - - - - - -                           - - - - - - - -
```
which looks like a pyramid for sure! This explains why it's called `ChunkPyramid`. If we don't have chunk unloading in 
Minecraft, this would be the final look of the chunks and their statuses. Remember this pyramid like insight, this will 
be useful in the next part, where we introduce the tracking of needed chunks and chunk unloading.

