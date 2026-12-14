# About Pyromancer

![Boom](assets/BigBoom.gif)

## What is Pyromancer?
Pyromancer fireworks is an Unreal Engine 5 plugin designed to create semi-realistic firework effects
using the Niagara particle system engine, geared towards effect modularity, variety, and performance.

## Key features:
- Dozens of configuration options per-effect allow for literally millions of unique effects
- Composable effects - if millions wasn't enough, you can combine multiple of them to make it billions
- Shell-of-shells - the sprites in any effect can be used to spawn other effects
- Performance - Pyromancer is designed for large-scale displays. Traditionally, one particle effect is 
one Niagara system, so effect numbers were limited. Pyromancer groups even seemingly unrelated effect instances
into just a handful of Niagara systems. This is efficient to the point where between 8000 and 25000 individually 
configurable effects can be spawned per second, depending on hardware and effect configuration.