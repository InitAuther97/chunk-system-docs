# Introduction

On the road of modding, we all run into all kinds of problems. It's your favorite game but, at some moment, it's way too complex, and it blows your mind.
Since only some of you are familiar with this system, let's start with some cases that are apparently common but also hard to understand.

As a Minecraft modder, no matter whether I use Fabric and NeoForge (in fact I use both), I love to bring whatever I want into the game! 
I have been a genuine Minecraft technology mod player since 13 y.o., and when it comes to my mind to add something, 
that's definitely going to be a cool block machine that consumes inputs and yields the respective products into the next machine!...

## Case 1: chunk cache miss

So I've written a cool machine base that transfers the products to the first available receiver surrounding the machine block. 
If there's no available receiver, it will retry every 20 ticks. *
With this cool base layer, I make a lot of machine blocks and complex recipes, and it's finally time for me and my friend to try it!

We explore all possible combinations and produce many good products. The machine doesn't work when we're far away.
I know from the Internet something like chunks. The world is divided into chunks. Chunks may load or unload when we're close,
or far away, to relieve some server pressure.

We build machines all around the world, to seek and extract resources and process them into everything we want. 
This is all very happy, until one day, we start to get teleported back when we're walking. 
It means that the server is under pressure. So I install [Spark](https://github.com/lucko/spark) to assist me in profiling.
The result reveals some method in my machine base being hot and expensive. Inside, `ServerLevel.getChunk(...)` is taking a long time.
What should I do?...

## Case 2: reentrance

I realize that I should not query block entity at such a disastrous rate. This time I'm smart. Instead of querying 
the surrounding of the machine block, I turn to receive information through block updates and cache receivers. 
In this way, when a machine is placed or removed, the machine nearby will know it immediately.
In order to deal with chunks' lifecycle, I attach listeners to chunk loading and chunk unloading, 
and for all machines in the chunk, notify their neighbors to remove or add this machine from or to their cached lists.
In this implementation, no more active `getChunk` and the game should run fast like an arrow!

I hop to launch the game. But it doesn't work! The game is surely running fast, but just somehow crashed after me 
wandering around the save. In the crash log, `ServerLevel.getChunk(...)` appeared again! How annoying is this `getChunk`!
...

## Case 3: thread safety

I make a 
