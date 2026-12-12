# System discriminators and batching
Pyromancer achieves its high spawn rates of over 10k effects/second by batching separate effects into the same
Niagara system, avoiding the need to spawn new systems or actors for each effect, or even recycle them in a pool.

This mostly works automatically in the background, but there is one thing you should know about the batching. 
Some effects are just incompatible and cannot be grouped. Pyromancer decides this by calculating a discriminator object
for each system. The only value in the stock install which affect this are the trail type and trail spawn rate. 

What this means is, spawning 1000 effects with identical trail configs is very fast. Spawning 1000 effects each with 
a different trail type or spawn rate creates persistent lag and overhead. I would suggest having a limit of 10-12 
trail spawn rate values per trail type.