# Spawning an effect
There are several ways to spawn effects in Pyromancer, but the simplest is the PyromancerGlobalCoordinator world subsystem.

## Static spawn:
The simplest way to spawn an effect is to get the PyromancerGlobalCoordinator subsystem and call the SubmitEffect
function or blueprint node. Next, use a CreatePeony function or equivalent node to create a peony effect config and 
connect the output to the 'Effects' input (it will spawn a conversion to an array). Provide a (0, 0, 1) forward vector
and a location, delay, sound type and volume of your choice.
![Example of spawning a basic effect](assets/SubmitEffectManual.png)
This should create a simple one-off effect with the specified parameters. 

## Next up:
This does it for the basic setup. To learn how to create more complex effects, spawn shells or use spawn-patterns, 
continue to the [Pyromancer concepts and configs](EffectConceptsAndTypes.md) section