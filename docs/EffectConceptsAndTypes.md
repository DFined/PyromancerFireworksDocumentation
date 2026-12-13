# Effect concepts and types
Pyromancer is structured to make effects modular, simple and composable

## What is an effect? 
In Pyromancer a primitive effect is a set of particles that are spawned together from one config instance. As Pyromancer
is designed for modularity and composability, primitive effects are relatively simple but can be
composited over one another to create more complex effects. Despite being relatively simple,
they can still be configured into well into the millions of visually distinct forms on their own. Here are the main
parameters that can be configured for a single primitive effect. These can all be viewed in practice in the demo level
shipped with the plugin.

## Basic simulation parameters:
Things like lifetime, particle count, sprite size, velocity, etc. These are all pretty self-explanatory.

### Shapes:
Pyromancer recognizes 4 distinct shapes:

- A peony - uniform sphere, stereotypical firework shape. Can be created with [CreatePeony](FunctionsReference.md#createpeony)

![Peony](assets/Shapes/Peony.gif)

- A Burst - non-uniform sphere. Can be created with [CreateBurst](FunctionsReference.md#createburst)

![Burst](assets/Shapes/Burst.gif)

- A Ring

![Ring](assets/Shapes/Ring.gif) Can be created with [CreateRing](FunctionsReference.md#createring)

- A Cone

![Cone](assets/Shapes/Cone.gif) Can be created with [CreateCone](FunctionsReference.md#createcone)

But depending on the both the basic parameters and the shape's own configuration, there are actually around a dozen
distinct shapes that can be created from these 4.


### Clustering
Any effect can have particle clustering added, causing particles to be grouped up into clusters. The spacing within 
a cluster can also be configured with [CreateCluster](FunctionsReference.md#addclustering):

![ClusterPeony](assets/Clusters/PeonyCluster.gif) ![ClusterCone](assets/Clusters/ConeCluster.gif)

### Colors
In addition to the base color, any effect can have a [secondary color](FunctionsReference.md#addsecondcolor) added. In addition to that, it can be configured
with a color lerp function. The color lerp has its own series of parameters and can be set up into:
- [A color flash](FunctionsReference.md#addcolorflash)

![Flash](assets/Colors/ColorFlash.gif)

- [A color change](FunctionsReference.md#addcolorchange)

![Change](assets/Colors/ColorChange.gif)

- [Changing to a color and back multiple times](FunctionsReference.md#addcolorflash)

![MultiFlash](assets/Colors/ColorMultiFlash.gif)

- [A color strobe effect](FunctionsReference.md#addcolorstrobe)

![Strobe](assets/Colors/ColorStrobe.gif)

- [A wave of color passing across the effect](FunctionsReference.md#addcolorwave)

![Wave](assets/Colors/ColorWave.gif)

- [A custom-configured change](FunctionsReference.md#addcustomcolorlerp)

### Trails
There are three basic trail types, which can also be added to any primitive effect:
- [A willow trail](FunctionsReference.md#makewillowtrail)

![Willow](assets/Trails/WillowTrail.gif)

- [A crackle trail](FunctionsReference.md#makecrackletrail)

![Crackle](assets/Trails/CrackleTrail.gif)

- [A smoke trail](FunctionsReference.md#makesmoketrail) - almost invisible by default, but can be made brighter

![Smoke](assets/Trails/SmokeTrail.gif)

### Movement
Any effect can also have a movement config. This can effect either the movement of the particles, or the movement
of the trail or both. Custom movement can be configured with [AddMovementCustom](FunctionsReference.md#addmovementcustom), 
but there are a few presets as well:

- Fish movement - doesn't move the sprites themselves, but makes a wavy trail to create the illusion of movement.
Can be added with [AddMovementFish](FunctionsReference.md#addmovementfish)


![Fish](assets/Movement/Fish.gif)

- Spirals movement - Also doesn't physically move the sprite, but rotates it to create a trail spiral
Can be added with [AddMovementSpirals](FunctionsReference.md#addmovementspirals)

![Spirals](assets/Movement/Spirals.gif)

- Bees movement - the sprite move sporadically and randomly like a swarm of bees
Can be added with [AddMovementBees](FunctionsReference.md#addmovementbees)

![Bees](assets/Movement/Bees.gif)

- Wheels movement - sprites tumble and eject their trails to create a chaotic flying-wheel effect
Can be added with [AddMovementWheels](FunctionsReference.md#addmovementwheels)

![Wheels](assets/Movement/Wheels.gif)
